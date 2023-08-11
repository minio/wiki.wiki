### Objective:

To show how to deploy a tenant in k8s

### Steps:

1. Install Operator:

```sh
kubectl apply -k github.com/minio/operator/resources/\?ref\=v5.0.7
```

2. Install Tenant:

```sh
kustomize build github.com/minio/operator/examples/kustomization/tenant-lite > tenant.yaml
kubectl apply -f tenant.yaml
```

> Expected:

<img width="1840" alt="Screenshot 2023-08-11 at 9 01 41 AM" src="https://github.com/cniackz/public/assets/6667358/8145fec5-ad2c-4ce7-84df-cd34a248631b">



