# OpenMetadata

The `openmetadata` package deploys OpenMetadata with platform-provided dependencies instead of the upstream dependency chart:

- PostgreSQL is provided by the OKDP `defaultDatabaseServer` contract.
- OpenSearch is provided by the OKDP `opensearch` service.
- TLS ingress is issued by the platform `selfSigned` cluster issuer.
- OIDC login is backed by the platform `defaultIdp` contract.
- Ingestion runs through OpenMetadata Kubernetes-native jobs, not a bundled Airflow instance.

## Security Model

OpenMetadata uses a confidential OIDC client named `openmetadata`. The sandbox Keycloak client is defined in `99-examples-context.yaml`, and its client secret is supplied by `local-secrets-provider` as `creds-openmetadata-oauth2`.

Application secrets are referenced from Kubernetes Secrets rather than embedded in the OpenMetadata package values:

- `creds-openmetadata-db` for PostgreSQL credentials.
- `creds-openmetadata-oauth2` for the OIDC client.
- `creds-openmetadata-security` for the OpenMetadata Fernet key.
- `creds-openmetadata-opensearch` for the dedicated OpenSearch user.

The local secrets package annotates generated secrets for namespace replication, so the same credentials are available to OpenMetadata and to the OpenSearch operator when it reconciles the `openmetadata` OpenSearch user.

## OpenSearch Access

The OpenSearch package context creates a dedicated `openmetadata` user and `openmetadata-search` role. The role avoids cluster administration permissions and grants index management permissions required by OpenMetadata search indexing.

OpenMetadata connects to the OKDP OpenSearch HTTPS endpoint using the platform ingress certificate chain. The `certs-bundle` trust-manager Secret is mounted into the OpenMetadata pods, and the Java-compatible PKCS12 bundle at `/cacerts/bundle.p12` is configured as the OpenSearch trust store.

## Ingestion

The package sets `pipelineServiceClientConfig.type` to `k8s`. The upstream chart creates the required service account and namespace-scoped RBAC for ingestion jobs. This avoids deploying a second Airflow runtime while keeping ingestion execution isolated from the OpenMetadata server process.

## Runtime Dependencies

The package declares these KuboCD dependencies:

- `database-server`
- `search`
- `ingress`
- `external-secrets`

For the sandbox release, deploy `tools`, `local-secrets-provider`, `cnpg-postgresql`, `opensearch-operator`, and `opensearch` before or together with OpenMetadata so replicated secrets and OpenSearch custom resources are reconciled.
