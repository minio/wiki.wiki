### Objective:

To show how to upgrade Operator and Tenant when using ArgoCD

### Pre-Steps:

1. Have a cluster ready and deployed with Operator and Tenant installed via ArgoCD as shown in our wiki or similar: [ArgoCD with MinIO Example](https://github.com/minio/wiki/wiki/How-to-deploy-MinIO-with-ArgoCD-in-k8s)

### Steps to Upgrade Operator:

1. Edit in your Git Repository the Operator Helm Chart by looking at our Supported Charts in https://github.com/minio/operator/tree/master/helm-releases or point your App to use new path for the chart with the objective of having new values defined in your Git Repo for your App.

* In this example I just changed the `PATH` from `minio-operator` to `minio-operator-5-0-9` where my repo is located at: https://github.com/cniackz/minio-argocd

2. Then Synch the changes and new Operator will be in place:

<img width="482" alt="Screenshot 2023-10-04 at 4 54 56 PM" src="https://github.com/cniackz/public/assets/6667358/35f98dd3-d6e7-4035-8fbf-09ecfe1396d7">

3. Operator is now in 5.0.9:

```sh
$ k get pods minio-operator-5df446dcc5-frlxt -n minio-operator -o yaml | k neat > operator-pod.yaml
```

```sh
$ yq '.spec.containers[0].image' operator-pod.yaml 
quay.io/minio/operator:v5.0.9
```

### Steps to Upgrade Tenant:

1. Similarly update the Tenant in your ArgoCD App by editing the values in your Helm Chart of your repo or pointing to a new one.

* In this example, I changed from `minio-tenant` to `minio-tenant-5-0-9` in my personal repo: https://github.com/cniackz/minio-argocd

<img width="478" alt="Screenshot 2023-10-04 at 4 59 19 PM" src="https://github.com/cniackz/public/assets/6667358/ba8c10b8-6642-443f-9113-160e126e5520">

2. Then Sync changes.

3. Now sts and minio pods are using the image `quay.io/minio/minio:RELEASE.2023-09-07T02-05-02Z` defined in the latest chart we provided.

```sh
$ k get pod myminio-pool-0-0 -n minio-tenant -o yaml | k neat > minio-pod.yaml
```

```sh
$ yq '.spec.containers[0].image' minio-pod.yaml 
quay.io/minio/minio:RELEASE.2023-09-07T02-05-02Z
```

4. Verify Tenant is still healthy:

<img width="1840" alt="Screenshot 2023-10-04 at 5 03 19 PM" src="https://github.com/cniackz/public/assets/6667358/3943fb46-86f9-4245-ad0a-65191732bc92">

```sh
$ k get tenant -n minio-tenant
NAME      STATE         AGE
myminio   Initialized   35m
```

```sh
$ k get tenant -n minio-tenant -o yaml > tenant.yaml
```

```sh
$ yq '.items[0].status' tenant.yaml 
availableReplicas: 4
certificates:
  autoCertEnabled: true
  customCertificates: {}
currentState: Initialized
drivesOnline: 16
healthStatus: green
pools:
  - legacySecurityContext: false
    ssName: myminio-pool-0
    state: PoolInitialized
provisionedBuckets: true
revision: 0
syncVersion: ""
usage:
  rawCapacity: 171798691840
  rawUsage: 689775116288
writeQuorum: 12
```