### PRs:

* https://github.com/minio/operator/pull/1734
* https://github.com/minio/operator/pull/1754

### Heads Up:

When you change or add something to helm consider ALL of these files:

* docs/tenant_crd.adoc
* helm/operator/templates/minio.min.io_tenants.yaml
* pkg/apis/minio.min.io/v2/types.go
* pkg/resources/statefulsets/minio-statefulset.go
* resources/base/crds/minio.min.io_tenants.yaml