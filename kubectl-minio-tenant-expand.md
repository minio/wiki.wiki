### Objective:

To expand tenant with minio plugin in k8s

### Documentation:

* https://min.io/docs/minio/kubernetes/upstream/reference/kubectl-minio-plugin/kubectl-minio-tenant-expand.html

### Steps:

1. Cluster with 8 nodes and 4 minio servers:

```sh
createcluster 8
installoperator
installtenant
```

2. Expand tenant:

```sh
kubectl minio tenant expand                            \
                     myminio                           \
                     --servers          4              \
                     --volumes          4              \
                     --capacity         10Gi           \
                     --namespace        tenant-lite    \
                     --storage-class    standard
```

3. Result:

```sh
$ kubectl minio tenant expand                            \
>                      myminio                           \
>                      --servers          4              \
>                      --volumes          4              \
>                      --capacity         10Gi           \
>                      --namespace        tenant-lite    \
>                      --storage-class    standard

Expanding Tenant 'myminio/tenant-lite' from 16 GiB to 26 GiB
```

![Screenshot 2023-08-17 at 2 22 03 PM](https://github.com/cniackz/public/assets/6667358/5bc4ebb3-5477-4169-95fa-7bec2d17dbb8)
