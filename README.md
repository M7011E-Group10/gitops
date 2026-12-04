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
```

Then we apply the root config:
```bash
kctl apply -f apps/root.yaml
```

We should delete hello-world-app, but that remains as an example for how we're supposed to add our own services later.
The old hello-world applications will probably still remain so we should remove them once we know that this works.
