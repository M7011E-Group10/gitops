To actually get this up and running on server, all we _should_ need to do is to first create the secrets (We obviously don't want them on this repo):
```bash
# Postgres for your 4 services
kctl create namespace db
kctl create secret generic postgres-credentials -n db \
  --from-literal=POSTGRES_PASSWORD='choose-a-password'

# Keycloak (it has its own Postgres inside the keycloak namespace)
kctl create namespace keycloak
kctl create secret generic postgres-credentials -n keycloak \
  --from-literal=POSTGRES_PASSWORD='kc-db-password'
kctl create secret generic keycloak-db-secret -n keycloak \
  --from-literal=username=keycloak --from-literal=password='kc-db-password'   # same password as the line above
kctl create secret generic keycloak-admin-secret -n keycloak \
  --from-literal=username=admin --from-literal=password='choose-an-admin-password'

# RabbitMQ (message broker for the gamenight services)
# NOTE: only applied the first time RabbitMQ starts on an empty volume.
kctl create namespace rabbitmq
kctl create secret generic rabbitmq-credentials -n rabbitmq \
  --from-literal=RABBITMQ_DEFAULT_USER=gamenight \
  --from-literal=RABBITMQ_DEFAULT_PASS='choose-a-rabbitmq-password'

# GameNight dev services
kctl create namespace gamenight-dev
kctl create secret generic gamenight-secrets -n gamenight-dev \
  --from-literal=DATABASE_URL='postgresql+asyncpg://postgres:<db-password>@postgres-service.db.svc.cluster.local:5432/gamenight' \
  --from-literal=RABBITMQ_URL='amqp://gamenight:<rabbit-password>@rabbitmq.rabbitmq.svc.cluster.local:5672/'

# Only required if the GHCR packages are private and image.pullSecrets is configured
kctl create secret docker-registry ghcr-credentials -n gamenight-dev \
  --docker-server=ghcr.io \
  --docker-username='<github-user>' \
  --docker-password='<github-token-with-read:packages>'
```

The services reach RabbitMQ at `amqp://gamenight:<password>@rabbitmq.rabbitmq.svc.cluster.local:5672/`.
The management UI isn't exposed publicly, use `kctl port-forward -n rabbitmq svc/rabbitmq 15672` and open http://localhost:15672.

Then we apply the root config:
```bash
kctl apply -f apps/root.yaml
```

If the main Postgres volume already exists, `POSTGRES_DB` will not create the
database retroactively. Create it once with:

```bash
kctl exec -n db postgres-statefulset-0 -- createdb -U postgres gamenight
```

Keycloak imports the `gamenight` realm and roles, but not users or passwords.
Create users through Keycloak and assign the `member` or `host` realm role.
