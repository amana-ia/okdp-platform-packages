# OpenSearch Runtime

OpenSearch is packaged as an OKDP managed runtime. The service package deploys
an `OpenSearchCluster` through the OpenSearch Kubernetes Operator and renders
operator-managed bootstrap resources for security roles, role mappings, tenants,
index templates, ISM policies, and optional snapshot repositories.

## Package Layout

- `packages/system/opensearch-operator/opensearch-operator.yaml` installs the
  OpenSearch operator and CRDs.
- `packages/services/opensearch/opensearch.yaml` deploys the OpenSearch cluster,
  Dashboards, ingress, TLS, and bootstrap resources.
- `30-service-context.yaml` defines the reusable `opensearch` service context.
- `99-examples-context.yaml` contains optional Trino and Jupyter connection
  examples.
- `releases/opensearch-operator.yaml` and `releases/opensearch.yaml` are the
  release manifests used by the default package stack.

## Security Defaults

The service package enables generated HTTP and transport TLS by default. It also
applies pod-level hardening defaults:

- `runAsNonRoot: true`
- `fsGroup: 1000`
- `allowPrivilegeEscalation: false`
- TLS hot reload enabled for generated HTTP and transport certificates

The base service context renders three operator-managed roles:

- `okdp-search-admin` for platform administrators.
- `okdp-search-writer` for data engineers and indexing workloads.
- `okdp-search-reader` for analysts and read-only search consumers.

The default role mappings use backend roles expected from the OKDP identity
provider:

- `okdp-admins` and `platform_admin`
- `data-engineers` and `data_engineer`
- `analysts`, `business_analyst`, and `data_scientist`

## Bootstrap Resources

Bootstrap is controlled by `parameters.bootstrap.enabled`. When enabled, the
package combines the objects from `context.opensearch.bootstrap` with any
additional objects passed as package parameters.

Supported bootstrap lists:

- `roles`
- `users`
- `usersRoleBinding`
- `tenants`
- `actionGroups`
- `snapshotRepositories`
- `componentTemplates`
- `indexTemplates`
- `ismPolicies`

The default context creates:

- shared `okdp` and `observability` Dashboards tenants;
- an `okdp-base` component template;
- an `okdp-template` index template for `okdp-*`;
- an `okdp-retention` ISM policy that deletes derived indexes after 30 days.

## Snapshots

Snapshot repositories are intentionally empty by default because the repository
credentials and plugin availability are environment-specific. Production
environments should add a repository through `context.opensearch.bootstrap` or
the `snapshotRepositories` parameter, then validate backup and restore before
enabling retention policies that delete data.

Example shape:

```yaml
snapshotRepositories:
  - name: okdp-snapshots
    type: s3
    settings:
      bucket: opensearch-snapshots
      region: us-east-1
      base_path: okdp
      endpoint: seaweedfs-s3.default.svc.cluster.local:8333
      path_style_access: true
```

## Consumer Integrations

OpenSearch is a derived serving layer, not the lakehouse source of truth.
Spark, Trino, Jupyter, and Airflow should write searchable projections and
operational documents while keeping durable analytical data in Iceberg/Hive.

Optional integrations are documented in `99-examples-context.yaml`:

- Trino catalog connection `opensearch`
- Jupyter/PySpark connection `opensearch`
- Airflow environment variables for the API, Dashboards, and in-cluster service
- example notebooks and DAGs in `amana-ia/okdp-examples-public`

The Trino and Jupyter OpenSearch connections are not active by default. Add
`opensearch` to `trino.catalogs` or `jupyterHub.pyspark` only after credentials
and namespace access have been configured.
