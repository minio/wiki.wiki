# Purpose
This doc will guide on how to create a secret that stores a private key and a self public signed certificate

We will save those private key and public certificate in a secret called `external-client-cert` under the tenant namespace, then we will instruct in Tenant to use that secret in the `externalClientCertSecret` field.

# What is this certificate for?

For the MinIO server to talk to KES service, MinIO on this scenario is a client, and in order for MinIO to authenticate itself with KES, needs an authentication method, instead of user/password (BasicAuth), JWT or other methods, here we use a certificate for mutual TLS (mTLS)

# Create the certificate

## Private key

We begin by creating a self signed private key, using Elliptic curve P256

```sh
openssl ecparam -name prime256v1 -genkey -noout -out private.key
```

Optinally you could use a different algorithm, ie: using RSA
```sh
openssl genrsa -out private.key 2048
```

## Certificate the certificate

We will create both, the signing request and the certificate in the same command

```sh
# make sure to replace here <tenant name> and <tenant namespace>
openssl req -new -key private.key -out curve.csr \
-out public.crt  -x509 -days 360 \
-subj "/O=system:nodes/CN=system:node:*.<tenant name>-hl.<tenant namespace>.svc.cluster.local" \ 
-addext "subjectAltName=DNS:minio.<tenant namespace>.svc.cluster.local,DNS:minio.<tenant namespace>,DNS:minio.<tenant namespace>.svc,DNS:*.<tenant name>-hl.<tenant namespace>.svc.cluster.local,DNS:*.<tenant namespace>.svc.cluster.local" \
-addext "keyUsage=digitalSignature,keyEncipherment" \
-addext "extendedKeyUsage=clientAuth" \
-addext "basicConstraints = CA:FALSE"
```

## Create the `external-client-cert` secret
Finally, we create a secret for the Tenant to use

```sh
kubectl create secret generic --from-file=./private.key --from-file=./public.crt external-client-cert -n <tenant namespace>
```

# Setup the tenant

Last step is to instruct the tenant to use the certificates we stored in the secret `external-client-cert`, set this secret name in the tenant yaml CRD

```yaml
apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  name: <tenant name>
  namespace: <tenant namespace>
spec:
...
  externalClientCertSecret: 
    name: external-client-cert
    type: Opaque
```


## (Optional) Verify the certificate

To verify the certificate is issued with all properties are expected we can visualize it
```sh
openssl x509 -in public.crt -noout -text
```

The Output could be as following:
```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            d3:ab:1d:89:d4:b7:a2:9e
    Signature Algorithm: ecdsa-with-SHA256
        Issuer: O=system:nodes, CN=system:node:*.tenanname-hl.tenantnamespace.svc.cluster.local
        Validity
            Not Before: Mar 20 21:07:31 2023 GMT
            Not After : Mar 14 21:07:31 2024 GMT
        Subject: O=system:nodes, CN=system:node:*.tenanname-hl.tenantnamespace.svc.cluster.local
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub: 
                    04:23:75:57:c7:a9:fe:72:2e:52:61:23:cc:72:48:
                    f8:05:36:51:2a:33:9e:88:ca:0a:bc:05:8e:d9:e0:
                    ca:9d:b9:37:f4:3b:f7:0a:a9:d4:a5:a2:c9:c1:8b:
                    09:4d:97:68:52:a0:2c:1b:b0:6d:e8:ee:89:03:79:
                    29:1a:bd:ae:ba
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Subject Alternative Name: 
                DNS:minio.tenantnamespace.svc.cluser.local, DNS:minio.tenantnamespace, DNS:minio.tenantnamespace.svc, DNS:*.tenanname-hl.tenantnamespace.svc.cluster.local, DNS:*.tenantnamespace.svc.cluster.local
            X509v3 Key Usage: 
                Digital Signature, Key Encipherment
            X509v3 Extended Key Usage: 
                TLS Web Client Authentication
    Signature Algorithm: ecdsa-with-SHA256
         30:45:02:21:00:af:78:96:60:6f:47:a5:b9:90:63:e6:47:18:
         95:18:2a:7f:d8:eb:42:c3:ef:94:ba:a0:07:80:65:b4:32:50:
         6d:02:20:2a:b3:8d:82:30:e0:97:0c:f2:3f:1c:02:f5:96:56:
         a9:27:e9:8b:58:af:c8:d7:93:75:6e:8a:33:83:61:53:3e
```
