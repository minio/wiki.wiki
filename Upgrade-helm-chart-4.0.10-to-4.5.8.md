# Upgrade path

Assuming the helm repo is called `minio-operator` and installed as follows

```sh
helm repo add minio-operator https://operator.min.io
```

Upgrade starting from helm chart minio-operator/minio-operator 4.0.10 to minio-operator/operator 4.5.8 you will need to do the upgrade in steps:
|upgrades|
|-|
|4.0.10 -> 4.2.3|
|4.3.6 -> 4.3.6 # The bridge version|
|4.3.6 -> 4.5.8|

## Abstract

The entire list of checks before jump between versions is documented here https://min.io/docs/minio/kubernetes/eks/operations/install-deploy-manage/upgrade-minio-operator.html#upgrade-minio-operator, although that guide only covers the upgrades using minio krew plugin, not the specifics for helm charts, will try to cover the specifics on this guide.

Versions 4.0.10 and 4.2.3 are still on the same helm chart minio-operator/minio-operator so a simple help upgrade will be (mostly) enough.

However starting version 4.3.6 we renamed the chart from `minio-operator` to `operator`, so the repor shows the two operator charts as shown below:

```sh
>helm search repo minio-operator                                                                                   
NAME                         	CHART VERSION	APP VERSION	DESCRIPTION                    
minio-operator/minio-operator	4.3.7        	v4.3.7     	A Helm chart for MinIO Operator
minio-operator/operator      	5.0.7        	v5.0.7     	A Helm chart for MinIO Operator
minio-operator/tenant        	5.0.7        	v5.0.7     	A Helm chart for MinIO Operator
```

There is a version that exists in both, that is 4.3.6, this the `bridge chart` will help us move from one chart to another in a fairly simple way.

# Upgrades 

## Install 4.0.10

```sh
helm install operator --namespace minio-operator --create-namespace minio-operator/minio-operator --version v4.0.10
```

## Upgrade helm chart v4.0.10 -> v4.2.3. 

### bakup the tenant

As a precaution measure, backup the tenant resource and secrets

```sh
kubectl get tenant minio1 -n minio-operator  -oyaml > minio1.4.0.10.yaml
kubectl get secret minio1-secret -n minio-operator -oyaml > minio1-secret.yaml
kubectl get secret minio1-tls -n minio-operator -oyaml > minio1-tls.yaml
kubectl get secret minio1-console-tls -n minio-operator -oyaml > minio1-console-tls.yaml
```

### add security context
If the spec.pools.securityContext field does not exist for a Tenant, the tenant pods could run as root, it's needed to add the securityContext to the pools to avoid run as root

```sh
#pool 0
kubectl patch tenant minio1 -p '[{"op": "add", "path": "/spec/pools/0/securityContext", "value":{}}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/0/securityContext/runAsUser", "value":1000}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/0/securityContext/runAsGroup", "value":1000}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/0/securityContext/fsGroup", "value":1000}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/0/securityContext/runAsNonRoot", "value":true}]' -n minio-operator --type=json

# pool 1
kubectl patch tenant minio1 -p '[{"op": "add", "path": "/spec/pools/1/securityContext", "value":{}}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/1/securityContext/runAsUser", "value":1000}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/1/securityContext/runAsGroup", "value":1000}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/1/securityContext/fsGroup", "value":1000}]' -n minio-operator --type=json
kubectl patch tenant minio1 -p '[{"op": "replace", "path": "/spec/pools/1/securityContext/runAsNonRoot", "value":true}]' -n minio-operator --type=json
```

### upgrade chart to v4.2.3

```sh
helm upgrade operator --namespace minio-operator --create-namespace minio-operator/minio-operator --version v4.2.3
```

I did a test on my local and found that `tenant1` and `minio1-secret` resources were removed after the upgrade, probably because the CSR changed, so is needed to recreated the tenant as follows.

```sh
kubectl apply -f minio1-secret.yaml
kubectl apply -f minio1-tls.yaml
kubectl apply -f minio1-console-tls.yaml
kubectl apply -f minio1.4.0.10.yaml
```

## Upgrade helm 4.2.3 -> 4.3.6

THis is a simple upgrade, nothing break here, just do a helm upgrade

```sh
helm upgrade operator --namespace minio-operator minio-operator/minio-operator --version v4.3.6
```

## replace minio-operator/minio-operator helm chart for minio-operator/operator

### Backup everything

```sh
# backup tenant
kubectl get tenant minio1 -n minio-operator  -oyaml > minio1.4.3.6.yaml
kubectl get secret minio1-secret -n minio-operator -oyaml > minio1-secret.yaml
kubectl get secret minio1-tls -n minio-operator -oyaml > minio1-tls.yaml
kubectl get secret minio1-console-tls -n minio-operator -oyaml > minio1-console-tls.yaml

# backup operator secrets
kubectl get secret operator-tls -n minio-operator -oyaml > operator-tls.yaml
kubectl get secret operator-webhook-secret -n minio-operator -oyaml > operator-webhook-secret.yaml
```

### uninstall helm repo

```sh
# uninstall chart
helm uninstall operator -n minio-operator
```

### reinstall helm, now using chart minio-operator/operator

```sh
helm install operator --namespace minio-operator minio-operator/operator --version v4.3.6
```

## Upgrade helm chart v4.3.6 -> v4.5.8

### Backup tenant

```sh
# backup tenant with a release version
kubectl get tenant minio1 -n minio-operator  -oyaml > minio1.4.3.6.yaml
```
### Remove the CRD

If we try the upgrade to v4.5.8 a this moment it wil fail complaining on the CRD not being managed by helm and will stop the upgrade.

```
helm upgrade operator --namespace minio-operator minio-operator/operator --version v4.5.8
Error: UPGRADE FAILED: rendered manifests contain a resource that already exists. Unable to continue with update: CustomResourceDefinition "tenants.minio.min.io" in namespace "" exists and cannot be imported into the current release: invalid ownership metadata; label validation error: missing key "app.kubernetes.io/managed-by": must be set to "Helm"; annotation validation error: missing key "meta.helm.sh/release-name": must be set to "operator"; annotation validation error: missing key "meta.helm.sh/release-namespace": must be set to "minio-operator"
```

To workaroud this error we need to delete the CRD and then upgrade the chart to version 4.5.8

!!WARNING:
This will delete the tenant for a moment, once the upgrade is applied we will need to recreate the tenant

```sh
# delete CRD
kubectl delete crd tenants.minio.min.io

# upgrade helm chart
helm upgrade operator --namespace minio-operator minio-operator/operator --version v4.5.8
```
### Modify tenant - breaking change

On this chart version jump the CRD `tenants.minio.min.io` had a breaking change: minio console no longer is distributed as a standalone container, the same minio container will have both minio service and minio console service.
To update the tenant we only need to remove the `.spec.console` section from the tenant YAML

```sh
yq -i 'del .spec.console' minio1.4.3.6.yaml
```

### Recreate the tenant

```sh
#recreate the tenant
kubectl apply -f minio1.4.3.6.yaml
```
