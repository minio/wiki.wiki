### Objective:

To deploy Operator with ArgoCD and Kustomize

### Links:

* https://github.com/cniackz/public/wiki/How-to-deploy-MinIO-with-ArgoCD-in-k8s
* https://kubebyexample.com/learning-paths/argo-cd/argo-cd-working-kustomize
* https://subnet.min.io/issues/9690

### Steps:

1. Create cluster:

```sh
createcluster nodeport
```

2. Install ArgoCD:

```sh
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
echo "a"
```

3. Expose ArgoCD externally, so you can manage apps with Argo, I suggest `NodePort` because it is more stable that `port-forward` but feel free to use any method as long as it works:

<img width="1840" alt="image" src="https://user-images.githubusercontent.com/6667358/229880100-17ab3360-c992-462b-b18e-a9aa7d69d403.png">

* URL: https://localhost:30081/

<img width="1840" alt="Screenshot 2023-04-04 at 5 24 10 PM" src="https://user-images.githubusercontent.com/6667358/229926051-0175b960-31b7-4b99-8aea-f997f7462880.png">

4. Login to ArgoCD:

```sh
# To get the password from the k8s Secret
argocd admin initial-password -n argocd
argocd login localhost:30081
```

> Expected:

```sh
$ argocd login localhost:30081
WARNING: server certificate had error: tls: failed to verify certificate: x509: certificate signed by unknown authority. Proceed insecurely (y/n)? y 
Username: admin
Password: 
'admin:login' logged in successfully
Context 'localhost:30081' updated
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
Context 'localhost:30081' updated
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
kubectl create namespace minio-operator
```

```sh
argocd app create minio-operator \
--repo https://github.com/minio/operator.git \
--path resources \
--dest-namespace minio-operator \
--dest-server https://kubernetes.default.svc \
--insecure \
--upsert
```

![Screenshot 2023-10-12 at 5 47 26 PM](https://github.com/cniackz/public/assets/6667358/365f3780-a7e2-47dd-850f-40db5c45a4b9)

![Screenshot 2023-10-12 at 5 47 50 PM](https://github.com/cniackz/public/assets/6667358/025711d4-d962-4b1b-9f9b-a6eafb35735c)

![Screenshot 2023-10-12 at 5 48 06 PM](https://github.com/cniackz/public/assets/6667358/73080068-b7e6-4ea4-bca5-b7908b7bd855)
