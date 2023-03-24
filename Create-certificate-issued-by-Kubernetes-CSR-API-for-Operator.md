
This doc will guide on how to create a secret that stores a self signed private key and a Kubernetes issued public certificate.

We will save those private key and public certificate in a secret called `operator-tls` for Operator to use.

## Private key

We begin by creating a self signed private key, using Elliptic curve P256

```sh
openssl ecparam -name prime256v1 -genkey -noout -out private.key
```

Optinally you could use a different algorithm, ie: using RSA
```sh
openssl genrsa -out private.key 2048
```

## Certificate signing request

Then create a signing request
```sh
openssl req -new -key private.key -out curve.csr \
-subj "/O=system:nodes/CN=system:node:operator.minio-operator.svc" \
-addext "subjectAltName = DNS:operator,DNS:operator.minio-operator.svc,DNS:operator.minio-operator.svc.cluster.local"
```

## Create CSR Request

Get the csr in base64
```sh
cat curve.csr | base64
```
Copy this inside a csr-manual.yaml file

```yaml
#csr-manual.yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: operator-minio-operator-csr
spec:
  request: <copy base64 encoded curve.csr here> 
  signerName: kubernetes.io/kubelet-serving
  expirationSeconds: 604800 #extend here for 1 year long
  groups:
  - system:serviceaccounts
  - system:serviceaccounts:minio-operator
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
kubectl apply -f csr-manual.yaml
```

## Approve CSR, get the public certificate issued by k8s

Approve CSR
```sh
kubectl certificate approve operator-minio-operator-csr
```

Get the public crt to local filesystem
```sh
kubectl get csr operator-minio-operator-csr -o jsonpath="{.status.certificate}" | base64 --decode > public.crt
```

### (Optional) Verify the certificate

Extract the certificate from the CSR resource, base64 decode and read with OpenSSL
```sh
kubectl get csr operator-minio-operator-csr -ojsonpath="{.status.certificate}" | base64 --decode | openssl x509 -noout -text
```

A certificate description similar to this would appear:
```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            19:35:68:7b:bc:16:51:b1:95:14:15:45:13:27:e2:b7
    Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN=kubernetes
        Validity
            Not Before: Mar 15 22:25:10 2023 GMT
            Not After : Mar 14 22:25:10 2024 GMT
        Subject: O=system:nodes, CN=system:node:operator.minio-operator.svc
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub: 
                    04:5b:53:08:98:54:8f:45:c9:e9:15:49:73:cc:50:
                    fe:32:ec:33:de:f8:79:6e:87:a9:7d:01:3e:c3:b0:
                    20:21:69:46:33:a5:44:92:18:90:79:4f:b4:e5:d9:
                    a7:94:5f:b1:4b:73:57:e3:3a:cc:d8:be:24:94:3f:
                    32:2d:d3:f4:38
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Key Usage: critical
                Digital Signature, Key Encipherment
            X509v3 Extended Key Usage: 
                TLS Web Server Authentication
            X509v3 Basic Constraints: critical
                CA:FALSE
            X509v3 Authority Key Identifier: 
                keyid:73:58:4C:D0:20:80:2A:C4:7A:5E:EE:26:C0:28:50:CA:F2:05:48:73

            X509v3 Subject Alternative Name: 
                DNS:operator, DNS:operator.minio-operator.svc, DNS:operator.minio-operator.svc.cluster.local
    Signature Algorithm: sha256WithRSAEncryption
         64:1c:de:99:cd:54:e8:eb:08:fd:89:c5:6a:94:a5:29:dd:a9:
...
```

## Create the `minio-operator` secret
Finally, we create a secret for Operator to use

```sh
kubectl create secret generic --from-file=./private.key --from-file=./public.crt operator-tls -n minio-operator
```

Next operato start will not attempt to create the certificate & secret, will be using the one we stored in the secret `minio-operator`