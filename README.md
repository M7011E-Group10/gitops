# GameNight GitOps

Helm charts and Argo CD configuration for running [GameNight](https://github.com/M7011E-Group10/gamenight)
on a K3s cluster. Argo CD watches the `main` branch of this repository and applies what it finds.

This README covers setting everything up from an empty server. How the application works is described in
the [architecture](https://github.com/M7011E-Group10/gamenight/blob/documentation/docs/architecture.md) and
[deployment](https://github.com/M7011E-Group10/gamenight/blob/documentation/docs/deployment.md) documents.
UNSURE IF WE SHOULD BRING UP THESE TWO SPECIFICALLY LIKE THIS OR JUST CALL OUT GAMENIGHT!

| Address                                        | What                          |
| ---------------------------------------------- | ----------------------------- |
| <https://gamenight-dev.group-10-m7011e-ltu.se> | GameNight                     |
| <https://keycloak.group-10-m7011e-ltu.se>      | Keycloak (accounts and login) |
| <https://argocd.group-10-m7011e-ltu.se>        | Argo CD (deployment status)   |

## Repository layout

```
apps/              Argo CD applications. root.yaml installs all the others
environments/dev/  values for the dev environment, including the deployed image tag
gamenight/         Helm chart: frontend and the four backend services
keycloak/          Helm chart: Keycloak, its PostgreSQL, and the gamenight realm
postgresql/        Helm chart: database for the backend services
rabbitmq/          Helm chart: message broker
setup/             Files for setting up the kubernetes cluster
```

## Setup

The platform steps (1-4) follow the [M7011E course tutorials](https://github.com/eislab-cps/m7011e), mainly
[5B (K3s and HTTPS)](https://github.com/eislab-cps/m7011e/blob/main/05b-k3s-setup/README.md) and
[11 (Argo CD)](https://github.com/eislab-cps/m7011e/blob/main/11-argocd-gitops/README.md). See those for
explanations and troubleshooting.

### Before you start

- An Ubuntu server with an **amd64** processor (the images are not built for ARM) and `sudo` access.
- Ports 80 and 443 reachable from the internet. Port 80 is needed to issue certificates.
- DNS records for the three addresses above, pointing at the server.

Using another domain or a fork? Make the changes in [Using your own domain or fork](#using-your-own-domain-or-fork)
first.

Run all commands on the server, in the same terminal session, since later steps reuse variables.

### 1. Install K3s

K3s includes `kubectl`, the Traefik ingress controller and the `local-path` storage class that the charts
use. Kubernetes 1.30 or later is required.

```bash
sudo apt-get update && sudo apt-get install -y curl ca-certificates git openssl
curl -sfL https://get.k3s.io | sh -

# Let your own user run kubectl. This overwrites any existing ~/.kube/config.
mkdir -p ~/.kube
chmod 700 ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown "$(id -un):$(id -gn)" ~/.kube/config
chmod 600 ~/.kube/config
# Store new kubeconfig in bashrc. Note that this only works if you use bash and you would need to do something similar for zsh or fish. Another option is to just setup an alias.
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
export KUBECONFIG=~/.kube/config

# Verify that it installed as intended.
kubectl get nodes          # should become Ready
kubectl get ingressclass   # should list traefik
kubectl get storageclass   # should list local-path
```

### 2. Install cert-manager

cert-manager requests and renews the HTTPS certificates.

```bash
# We still just use v1.21.3 but this could be changed, just check the compatibility first.
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.3/cert-manager.yaml
kubectl rollout status deployment/cert-manager -n cert-manager --timeout=300s
kubectl rollout status deployment/cert-manager-cainjector -n cert-manager --timeout=300s
kubectl rollout status deployment/cert-manager-webhook -n cert-manager --timeout=300s
```

### 3. Create the certificate issuers

The ingresses refer to these issuers by name. They are defined in
[`setup/cluster-issuers.yaml`](setup/cluster-issuers.yaml), so clone this repository first:

> [!Note]
> Before applying the file, replace `your@email.com` in it with your own address. It is an optional contact for the
> Let's Encrypt account, so you can also remove both `email` lines.

```bash
git clone https://github.com/M7011E-Group10/gitops.git ~/gitops
cd ~/gitops

kubectl apply -f setup/cluster-issuers.yaml
kubectl wait --for=condition=Ready clusterissuer --all --timeout=180s
kubectl get clusterissuers   # READY should be True for both
```

The charts use `letsencrypt-prod`. While experimenting, set `certIssuer` to `letsencrypt-staging` to avoid
Let's Encrypt's rate limits. Browsers do not trust staging certificates.

### 4. Install Argo CD

Install helm by following the [docs](https://helm.sh/docs/intro/install/). It is used to install Argo CD.

The chart in [`setup/argocd-install`](setup/argocd-install) is copied from the course and installs Argo CD
v2.13.2. Our settings are in [`argocd-values.yaml`](setup/argocd-install/argocd-values.yaml).

```bash
cd ~/gitops
helm install argocd ./setup/argocd-install \
  -f setup/argocd-install/argocd-values.yaml \
  -n argocd --create-namespace --timeout 10m

kubectl get pods -n argocd -w # Wait for all pods to show running and ready (takes around 3 minutes)
```

Log in to your chosen argocd domain as `admin` with this password, then change it under _User Info_:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d; echo
```

### 5. Create the secrets

Passwords are not stored in Git, so they must exist in the cluster before the applications start.

```bash
# Hex passwords, because characters such as @ and / would break the connection URLs
DB_PASSWORD=$(openssl rand -hex 24)
KC_DB_PASSWORD=$(openssl rand -hex 24)
KC_ADMIN_PASSWORD=$(openssl rand -hex 24)
RABBIT_PASSWORD=$(openssl rand -hex 24)

for ns in db keycloak rabbitmq gamenight-dev; do kubectl create namespace "$ns"; done

# PostgreSQL for the backend services
kubectl create secret generic postgres-credentials -n db \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD"

# Keycloak and its own PostgreSQL (both database secrets must have the same password)
kubectl create secret generic postgres-credentials -n keycloak \
  --from-literal=POSTGRES_PASSWORD="$KC_DB_PASSWORD"
kubectl create secret generic keycloak-db-secret -n keycloak \
  --from-literal=username=keycloak --from-literal=password="$KC_DB_PASSWORD"
kubectl create secret generic keycloak-admin-secret -n keycloak \
  --from-literal=username=admin --from-literal=password="$KC_ADMIN_PASSWORD"

# RabbitMQ
kubectl create secret generic rabbitmq-credentials -n rabbitmq \
  --from-literal=RABBITMQ_DEFAULT_USER=gamenight \
  --from-literal=RABBITMQ_DEFAULT_PASS="$RABBIT_PASSWORD"

# Connection strings for the backend services
kubectl create secret generic gamenight-secrets -n gamenight-dev \
  --from-literal=DATABASE_URL="postgresql+asyncpg://postgres:$DB_PASSWORD@postgres-service.db.svc.cluster.local:5432/gamenight" \
  --from-literal=RABBITMQ_URL="amqp://gamenight:$RABBIT_PASSWORD@rabbitmq.rabbitmq.svc.cluster.local:5672/"
```

> [!IMPORTANT]
> PostgreSQL, RabbitMQ and Keycloak only read these passwords the first time they start with an empty
> volume. Changing a secret later does not change the password, and can make logins fail.

### 6. Deploy everything

```bash
kubectl apply -f apps/root.yaml
kubectl get applications -n argocd -w   # Ctrl+C to stop watching
```

`root` creates the other applications from `apps/`. Wait until all five are `Synced` and `Healthy`.
Keycloak can take up to 10 minutes on a slow server, and the backend services may restart a few times while
they wait for PostgreSQL and RabbitMQ. The `gamenight` database and its tables are created automatically.

### 7. Set the default role and create users

The `gamenight` realm, its client and the roles `host` and `member` are imported when Keycloak first
starts, but no users are. Users need the role `member` or `host` to nominate and vote, so start by making
`member` the default. This only needs to be done once:

1. Open <https://keycloak.group-10-m7011e-ltu.se/admin> and log in as `admin`. To show the password:
   ```bash
   kubectl get secret keycloak-admin-secret -n keycloak -o jsonpath='{.data.password}' | base64 -d; echo
   ```
2. Switch from the `master` realm to **gamenight** in the top left corner.
3. Go to **Realm settings → User registration → Default roles** and select **Assign role**.
4. Select `member` and then **Assign**. If it is not listed, change the filter to **Filter by realm roles**.

Self-registration is turned off, so an administrator creates each account, also in the **gamenight** realm:

1. Under **Users**, select **Add user**. Fill in username, email, first name and last name, then **Create**.
2. Under **Credentials**, set a password.
3. To let the user withdraw other people's nominations, also assign the realm role `host` under
   **Role mapping**.

### 8. Check that it works

```bash
kubectl get pods -A          # everything Running or Completed
kubectl get certificate -A   # READY should be True for all three
curl -I https://gamenight-dev.group-10-m7011e-ltu.se
curl https://keycloak.group-10-m7011e-ltu.se/realms/gamenight/.well-known/openid-configuration
```

Finally, open GameNight, log in with the new user, create a game night, nominate a game and vote for it.
This exercises every part of the system.

## Using your own domain or fork

Make these changes on `main` before you start, and replace the addresses in the commands above.

| What                        | Where                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| GameNight address           | `domain` in `environments/dev/gamenight-values.yaml`                                                                |
| Keycloak address            | `domain` in `keycloak/values.yaml`, and `KEYCLOAK_ISSUER` and `keycloakUrl` in `gamenight/templates/configmap.yaml` |
| Addresses allowed to log in | `gamenightDomains` in `keycloak/values.yaml`                                                                        |
| Argo CD address             | `argocd.domain` in `setup/argocd-install/argocd-values.yaml`                                                        |
| Git repository              | `repoURL` in every file in `apps/`                                                                                  |
| Image registry              | `image.registry` in `gamenight/values.yaml`                                                                         |

The realm is only imported if it does not already exist. After the first start, changes to
`gamenightDomains` must also be made by hand in Keycloak, under **Clients → gamenight-api**.

## Day-to-day operation

### Releasing and rolling back

Merging to `main` in the application repository runs CI, builds the images and commits the new image tag to
`environments/dev/gamenight-values.yaml` here. Argo CD then deploys it, normally within a few minutes. To
roll back, revert that commit and push.

The pipeline needs these GitHub Actions secrets in the application repository:

| Secret                      | Purpose                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------- |
| `GHCR_USERNAME`, `GHCR_PAT` | Push images to GHCR (token with `write:packages`)                                     |
| `GITOPS_TOKEN`              | Update the image tag (token with read and write access to this repository's contents) |
| `CODECOV_TOKEN`             | Upload coverage reports                                                               |

The image packages on GHCR must be public, since the chart does not configure any pull credentials.

### Changing configuration

Change the files in this repository, not the cluster: Argo CD undoes manual changes. After changing
`gamenight-secrets`, restart the services so that they read it:

```bash
kubectl rollout restart deployment -n gamenight-dev
```

### RabbitMQ management page

It is not exposed publicly. Open an SSH tunnel from your own computer, run the port forward in that session,
then open <http://localhost:15672>:

```bash
ssh -L 15672:localhost:15672 <user>@<server>
kubectl port-forward -n rabbitmq svc/rabbitmq 15672   # on the server
```

## Troubleshooting

| Symptom                                                     | Likely cause and what to check                                                              |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Pod in `CreateContainerConfigError`                         | A secret from step 5 is missing. `kubectl describe pod <pod> -n <namespace>`                |
| Application stuck in `OutOfSync` with "namespace not found" | The namespace from step 5 is missing                                                        |
| Certificate not `READY`                                     | DNS or port 80 is not reachable, or the issuer is missing. `kubectl describe challenges -A` |
| "Invalid redirect URI" at login                             | The address is missing from the `gamenight-api` client in Keycloak                          |
| Every API request gives 401                                 | `KEYCLOAK_ISSUER` does not match the `issuer` shown in step 8                               |
| 403 when nominating or voting                               | The user has neither the `host` nor the `member` role                                       |
| Backend service keeps restarting                            | Wrong password in `gamenight-secrets`. `kubectl logs deployment/<service> -n gamenight-dev` |
