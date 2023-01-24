### Tested:

* Tue Jan 24 2023 at 5:34 pm Toronto Time

### Objective:

Install MinIO Tenant using cert-manager in k8s

### Steps:

1. Create cluster:

```sh
createcluster
```

> Expected:

```sh
Cesars-MacBook-Pro:~ cniackz$ createcluster
Deleting cluster "kind" ...
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.25.3) 🖼
 ✓ Preparing nodes 📦 📦 📦 📦 📦  
 ✓ Writing configuration 📜 
 ✓ Starting control-plane 🕹️ 
 ✓ Installing CNI 🔌 
 ✓ Installing StorageClass 💾 
 ✓ Joining worker nodes 🚜 
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Have a question, bug, or feature request? Let us know! https://kind.sigs.k8s.io/#community 🙂
```

2. Install Operator:

```sh
installoperator
```

> Expected:

```sh
Cesars-MacBook-Pro:~ cniackz$ installoperator
namespace/minio-operator created
customresourcedefinition.apiextensions.k8s.io/tenants.minio.min.io created
serviceaccount/console-sa created
serviceaccount/minio-operator created
clusterrole.rbac.authorization.k8s.io/console-sa-role created
clusterrole.rbac.authorization.k8s.io/minio-operator-role created
clusterrolebinding.rbac.authorization.k8s.io/console-sa-binding created
clusterrolebinding.rbac.authorization.k8s.io/minio-operator-binding created
configmap/console-env created
secret/console-sa-secret created
service/console created
service/operator created
deployment.apps/console created
deployment.apps/minio-operator created
```

3. Install cert-manager:

```sh
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.11.0/cert-manager.yaml
```

4. Install Tenant:

```sh
sleep 120 # wait 2 minutes
k apply -k ~/operator/examples/kustomization/tenant-certmanager
```

> Expected:

```sh
Cesars-MacBook-Pro:~ cniackz$ k apply -k ~/operator/examples/kustomization/tenant-certmanager
namespace/tenant-certmanager created
secret/storage-configuration created
secret/storage-user created
certificate.cert-manager.io/tenant-certmanager-cert created
issuer.cert-manager.io/tenant-certmanager-issuer created
tenant.minio.min.io/storage-certmanager created
```

5. It get installed:

<img width="1840" alt="Screenshot 2023-01-24 at 5 28 22 PM" src="https://user-images.githubusercontent.com/6667358/214435301-8d11329f-6512-4de3-a7fb-ae55bdda2762.png">

<img width="1840" alt="Screenshot 2023-01-24 at 5 28 38 PM" src="https://user-images.githubusercontent.com/6667358/214435342-04ce9139-ce72-4aaf-8f1f-9fa59a4b5e43.png">
