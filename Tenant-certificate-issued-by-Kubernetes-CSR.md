# Purpose
This doc will guide on how to create a secret that stores a private key and a Kubernetes issued public certificate.

We will save those private key and public certificate in a secret called `minio-tls` under the tenant namespace, then we will instruct in Tenant to use that secret in the `externalCertSecret` field.

# What is this certificate for?

For the MinIO to serve https connections to the MinIO S3 API.

# Create the certificate

## Private key

We begin by creating a self signed private key, using Elliptic curve P256

```sh
openssl ecparam -name prime256v1 -genkey -noout -out private.key
```

## Certificate signing request

Then create a signing request
```sh
# make sure to replace here <tenant name> and <tenant namespace>
openssl req -new -key private.key -out curve.csr -subj "/O=system:nodes/CN=system:node:*.minio.<tenant namespace>.svc.cluster.local" -addext "subjectAltName=DNS:minio.<tenant namespace>.svc.cluster.local,DNS:minio.<tenant namespace>,DNS:minio.<tenant namespace>.svc,DNS:*.<tenant name>-hl.<tenant namespace>.svc.cluster.local,DNS:*.<tenant namespace>.svc.cluster.local"
```

### Additional DNS Names:

You would normally set additional domains in the `Spec.CertConfig.DNSNames` tenant field if the Tenant S3 API will serve content from custom domains, lets say `minio.example.net.local`, please also add those in the `subjectAltName` extension like so:

```
-addext "subjectAltName=DNS:minio.example.net.local,DNS:minio.<tenant namespace>.svc.cluster.local,DNS:minio.<tenant namespace>,DNS:minio.<tenant namespace>.svc,DNS:*.<tenant name>-hl.<tenant namespace>.svc.cluster.local,DNS:*.<tenant namespace>.svc.cluster.local"
```

## Create CSR Request

Get the csr in base64
```sh
cat curve.csr | base64

```
Copy this inside a csr-tenant-manual.yaml file

```yaml
#csr-tenant-manual.yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: tenant-cert-csr
spec:
  request: <copy base64 encoded curve.csr here> 
  signerName: kubernetes.io/kubelet-serving
  expirationSeconds: 31536000 #extend to 1 year or whatever cert duration makes sense
  groups:
  - system:authenticated
  - system:nodes
  usages:
    - "digital signature"
    - "key encipherment"
    - "server auth"
  username: system:serviceaccount:minio-operator:minio-operator
```

> Note Regarding EKS 1.21 and 1.22:
> On EKS 1.22+ the signerName `kubernetes.io/legacy-unknown` is not allowed, you should set a signerName as in the example above or `beta.eks.amazonaws.com/app-serving`, for more details on CSR signing on EKS see [Certificate signing](https://docs.aws.amazon.com/eks/latest/userguide/cert-signing.html) documentation.
> On previos versions of EKS (1.21 and below) you could use the certificate CSR API `v1beta1` and send the signerName `kubernetes.io/legacy-unknown`.

> Note on Kubernetes 1.21 and below:
> The field `expirationSeconds` was introduced in Kubernetes 1.22, prior to that the field is silently droped and not honored.

Create CSR resource

```sh
kubectl apply -f csr-tenant-manual.yaml
```

## Approve CSR, get the public certificate issued by k8s

Approve CSR
```sh
kubectl certificate approve tenant-cert-csr
```

Get the public crt to local filesystem
```sh
kubectl get csr tenant-cert-csr -o jsonpath="{.status.certificate}" | base64 --decode > public.crt
```

## Create the `minio-tls` secret
Finally, we create a secret for the Tenant to use

```sh
kubectl create secret tls --key=./private.key --cert=./public.crt minio-tls -n <tenant namespace>
```

# Setup the tenant

Last step is to instruct the tenant to use the certificates we stored in the secret `minio-tls`, set this secret name in the tenant yaml CRD

```yaml
apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  name: <tenant name>
  namespace: <tenant namespace>
spec:
...
  externalCertSecret: 
    - name: minio-tls
      type: kubernetes.io/tls
```
