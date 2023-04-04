### Objective:

To deploy `MinIO` with `ArgoCD` in `k8s` cluster.

### Documentation:

* ArgoCD: https://argo-cd.readthedocs.io/en/stable/getting_started/
* Helm Chart: https://github.com/minio/operator/tree/master/helm-releases
* https://github.com/cniackz/public/wiki/How-to-deploy-MinIO-with-ArgoCD-in-k8s

### Steps:

1. Create cluster with `kind`:

* File: `~/bash-config/config-files/kind-config.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "127.0.0.1"
  apiServerPort: 6443
nodes:
  - role: control-plane
    extraPortMappings:
    - containerPort: 30080
      hostPort: 30080
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30081
      hostPort: 30081
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30082
      hostPort: 30082
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30083
      hostPort: 30083
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30084
      hostPort: 30084
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30085
      hostPort: 30085
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30086
      hostPort: 30086
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30087
      hostPort: 30087
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30088
      hostPort: 30088
      listenAddress: "127.0.0.1"
      protocol: TCP

```

```sh
kind delete cluster
kind create cluster --config ~/bash-config/config-files/kind-config.yaml
```

2. Install `ArgoCD`:

```sh
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

3. Expose ArgoCD externally, so you can manage apps with Argo, I suggest `NodePort` because it is more stable that `port-forward` but feel free to use any method as long as it works:

<img width="1840" alt="image" src="https://user-images.githubusercontent.com/6667358/229880100-17ab3360-c992-462b-b18e-a9aa7d69d403.png">

* URL: http://localhost:30080/

<img width="1840" alt="Screenshot 2023-04-04 at 5 24 10 PM" src="https://user-images.githubusercontent.com/6667358/229926051-0175b960-31b7-4b99-8aea-f997f7462880.png">

4. Login to ArgoCD:

```sh
# To get the password from the k8s Secret
argocd admin initial-password -n argocd
argocd login localhost:30080
```

> Expected:

```sh
$ argocd login localhost:30080
WARNING: server certificate had error: tls: failed to verify certificate: x509: certificate signed by unknown authority. Proceed insecurely (y/n)? y 
Username: admin
Password: 
'admin:login' logged in successfully
Context 'localhost:30080' updated
```

5. Update password:

```sh
argocd account update-password
```

> Expected:

```sh
$ argocd account update-password
*** Enter password of currently logged in user (admin): 
*** Enter new password for user admin: 
*** Confirm new password for user admin: 
Password updated
Context 'localhost:30080' updated
```

6. Set kind cluster to be used:

```sh
argocd cluster add kind-kind --in-cluster
```

> Expected:

```sh
$ argocd cluster add kind-kind --in-cluster
WARNING: This will create a service account `argocd-manager` on the cluster referenced by context `kind-kind` with full cluster level privileges. Do you want to continue [y/N]? y
INFO[0002] ServiceAccount "argocd-manager" created in namespace "kube-system" 
INFO[0002] ClusterRole "argocd-manager-role" created    
INFO[0002] ClusterRoleBinding "argocd-manager-role-binding" created 
INFO[0007] Created bearer token secret for ServiceAccount "argocd-manager" 
Cluster 'https://kubernetes.default.svc' added
```

7. Create MinIO Operator App:

```sh
############################################
#
# Create a Helm app
#
############################################
kubectl create namespace minio-operator
argocd app create minio-operator --repo https://github.com/cniackz/minio-argocd.git --path minio-operator --dest-namespace minio-operator --dest-server https://kubernetes.default.svc --insecure --upsert
```

> Expected:

```sh
$ kubectl create namespace minio-operator
namespace/minio-operator created
$ argocd app create minio-operator --repo https://github.com/cniackz/minio-argocd.git --path minio-operator --dest-namespace minio-operator --dest-server https://kubernetes.default.svc --insecure --upsert
application 'minio-operator' created
```

8. Login to the ui with user `admin` and password the one you set on step 5:

<img width="1840" alt="Screenshot 2023-04-04 at 5 29 03 PM" src="https://user-images.githubusercontent.com/6667358/229926953-5806a8a3-9756-4eac-a940-981bfc4e09cb.png">

9. Synchronize the App so it gets deployed:

<img width="1840" alt="Screenshot 2023-04-04 at 5 29 59 PM" src="https://user-images.githubusercontent.com/6667358/229927103-4683cec4-6b42-4f1c-b92f-f3cd98690303.png">

<img width="1840" alt="Screenshot 2023-04-04 at 5 30 15 PM" src="https://user-images.githubusercontent.com/6667358/229927145-e6360c1c-0a27-481d-8159-3f95974b7c10.png">

10. Expose MinIO Operator Service and access the UI:

<img width="1840" alt="Screenshot 2023-04-04 at 5 30 55 PM" src="https://user-images.githubusercontent.com/6667358/229927280-202b36e6-6ef8-43ca-9fe9-a5b55e122148.png">

<img width="1840" alt="Screenshot 2023-04-04 at 5 31 18 PM" src="https://user-images.githubusercontent.com/6667358/229927356-07446a9b-e7f7-41b3-b5aa-e689f7d7baa8.png">

11. Install/Deploy Tenant App in ArgoCD:

```sh
kubectl create namespace minio-tenant
argocd app create minio-tenant \
  --repo https://github.com/cniackz/minio-argocd.git \
  --path minio-tenant \
  --dest-namespace minio-tenant \
  --dest-server https://kubernetes.default.svc \
  --insecure \
  --upsert
```

> Expected:

```sh
$ kubectl create namespace minio-tenant
namespace/minio-tenant created
Cesars-MacBook-Pro:minio-argocd cniackz$ argocd app create minio-tenant \
>   --repo https://github.com/cniackz/minio-argocd.git \
>   --path minio-tenant \
>   --dest-namespace minio-tenant \
>   --dest-server https://kubernetes.default.svc \
>   --insecure \
>   --upsert
application 'minio-tenant' created
```

12. Synch the `minio-tenant` app and wait until is deployed, then expose the console service and access the buckets in the UI:

<img width="1840" alt="Screenshot 2023-04-04 at 5 59 24 PM" src="https://user-images.githubusercontent.com/6667358/229932201-6db65144-d417-43da-be6b-2e50f0bc993c.png">

<img width="1840" alt="Screenshot 2023-04-04 at 5 59 32 PM" src="https://user-images.githubusercontent.com/6667358/229932230-0412795f-41eb-49ef-9084-ee395840eead.png">

<img width="1840" alt="Screenshot 2023-04-04 at 6 00 15 PM" src="https://user-images.githubusercontent.com/6667358/229932351-73e2fb2f-f1dd-410d-96fa-f55055106faf.png">

