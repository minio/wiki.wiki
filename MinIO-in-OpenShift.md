# **I am totally grateful with Daniel Valdivia for finding this solution!**

Simple ideas for complex problems 👍 

### Objective:

To show how MinIO is installed in OpenShift

### Steps:

1. Go to: https://console.redhat.com/openshift/create/local

2. Download the version to your architecture:

<img width="1840" alt="Screenshot 2023-02-11 at 7 46 28 AM" src="https://user-images.githubusercontent.com/6667358/218258717-a7417ed2-884e-4ecb-a1c8-827dd432fad1.png">

3. Follow steps from: https://github.com/cniackz/public/wiki/crc and get your environment ready:

```sh
INFO All operators are available. Ensuring stability... 
INFO Operators are stable (2/3)...                
INFO Operators are stable (3/3)...                
INFO Adding crc-admin and crc-developer contexts to kubeconfig... 
Started the OpenShift cluster.

The server is accessible via web console at:
  https://console-openshift-console.apps-crc.testing

Log in as administrator:
  Username: kubeadmin
  Password: b9kmm-IyTc3-49TUK-ImHjc

Log in as user:
  Username: developer
  Password: developer

Use the 'oc' command line interface:
  $ eval $(crc oc-env)
  $ oc login -u developer https://api.crc.testing:6443
```

4. Login:

```sh
oc login -u kubeadmin https://api.crc.testing:6443
```

5. Install Operator

```sh
kubectl apply -k github.com/minio/operator/resources/\?ref\=v4.5.8
```

6. Allow permissions:

```sh
oc adm policy add-scc-to-user privileged -n minio-operator -z minio-operator
oc adm policy add-scc-to-user privileged -n minio-operator -z console-sa
oc adm policy add-scc-to-user privileged -n minio-operator -z default
oc adm policy add-scc-to-user privileged -n minio-operator -z builder
oc adm policy add-scc-to-user privileged -n minio-operator -z deployer
```

7. Reduce to one replica in the UI:

* https://console-openshift-console.apps-crc.testing

* Log in as administrator:
  * Username: kubeadmin
  * Password: b9kmm-IyTc3-49TUK-ImHjc

<img width="1840" alt="Screenshot 2023-02-11 at 7 50 13 AM" src="https://user-images.githubusercontent.com/6667358/218258893-6bedc418-0bb6-4b5c-af53-298b88b5461e.png">

<img width="1840" alt="Screenshot 2023-02-11 at 7 50 37 AM" src="https://user-images.githubusercontent.com/6667358/218258905-3965347f-4f35-4edf-9fd1-269d5fe0ae31.png">

8. Create a Route for Operator and access the location:

<img width="1840" alt="Screenshot 2023-02-11 at 7 51 15 AM" src="https://user-images.githubusercontent.com/6667358/218258934-1ae033ac-e40f-4a57-bcaa-f2642669d065.png">

<img width="1840" alt="Screenshot 2023-02-11 at 7 51 34 AM" src="https://user-images.githubusercontent.com/6667358/218258948-73a62b32-ca77-4c09-be41-f756261f3072.png">

* http://my-route-minio-operator.apps-crc.testing

<img width="1840" alt="Screenshot 2023-02-11 at 7 51 59 AM" src="https://user-images.githubusercontent.com/6667358/218258959-25b78242-ede6-4079-a990-d772bd276d1f.png">

9. Get the Secret from OpenShift UI, name is something like -> `minio-operator-token-wrfrp`:

<img width="1840" alt="Screenshot 2023-02-11 at 7 53 16 AM" src="https://user-images.githubusercontent.com/6667358/218259000-3a6402a7-c227-4033-a3ad-9410ab7aca6f.png">

<img width="1840" alt="Screenshot 2023-02-11 at 7 53 28 AM" src="https://user-images.githubusercontent.com/6667358/218259011-670679fc-e823-4201-8fa4-de4243504b7e.png">

* Copied token:

```sh
eyJhbGciOiJSUzI1NiIsImtpZCI6IlVGaXJ2cEszd0gxZEpHRl9NbWJLX3lwX0QtRjJYTFlObVhWejZhc1VibDgifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJtaW5pby1vcGVyYXRvciIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJtaW5pby1vcGVyYXRvci10b2tlbi13cmZycCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJtaW5pby1vcGVyYXRvciIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6IjI1ZTIwYWE4LWMyYzItNDhjNS1hYmRhLWM3ZWU1NzNiYTgyOCIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDptaW5pby1vcGVyYXRvcjptaW5pby1vcGVyYXRvciJ9.eRuTNE2DaP5XUOIIFKftlN4S8IAzOOpOh8olv8WRiLXgkJA47fBhd7xnwb3wqN9wMxCTV8sR5OTVi5QJ8BYwqHlcwnN9jVsw760ezYaIvLyvUby0dVO2aqJF5ZrzXVyMsjyNOIR4ZUITijpv4r4Hx4Fg7j78oNECWevTdH-eXkwTq7BkOdVpKLHBGPLHNrQtw5Ul8xDs1thD-o5lVUUNPCaZAJkaW-CM9JEya0HE8dCZOJRNoLR9OPEuYBo8qGg7o1cg3yRnLDRBVmonijXz8kzAYAs_eaNyMYZFptucsBZTjwddsT5OYlUXj21_olBJB8GkTr3rWEnQc30XESiaV3jrBkm0ZALyaDbscP7rofRaYD8oserjjLvaNAoVkZKaKrOoO-qlL2Ym2USuwiJfF0jKo03nz8IawbvSpoZ7YnHD5NcF5f1iOlQAGJkAo6yEybA5oTuLvBnqfaRP3MV4WWisnUuZFqFeVIqbyQCp6oownPd0mDUqMv4BzQszn2UhZM5hQl3AoqhMYBvJC5zpEddxUAFNeCLVI-7p7FYFVm1xZKtesL868Cr6T0YuR87wRttoNgH6zmJV3n_6cPRmn2ZIg7zvnCIShJe0tDjhltlDFqTcma-fE0TetEiAHv17KyAy68_L9qmM306p4goCMPMRm1Sk4f59G5mi_H2T3E4
```

<img width="1840" alt="Screenshot 2023-02-11 at 7 53 56 AM" src="https://user-images.githubusercontent.com/6667358/218259034-4a7430a4-e475-4eb9-a683-697f5b29fb9f.png">

10. Deploy a Tenant:

```sh
oc apply -k ~/operator/examples/kustomization/tenant-lite
oc create serviceaccount minio-operator -n tenant-lite
oc adm policy add-scc-to-user privileged -n tenant-lite -z minio-operator
oc adm policy add-scc-to-user privileged -n tenant-lite -z builder
oc adm policy add-scc-to-user privileged -n tenant-lite -z deployer
oc adm policy add-scc-to-user privileged -n tenant-lite -z default
```

11. Disable prometheus:

<img width="1840" alt="Screenshot 2023-02-11 at 7 56 00 AM" src="https://user-images.githubusercontent.com/6667358/218259173-41473743-6ac7-4d2f-9733-502a58923acb.png">

12. Change StorageClassName to `crc-csi-hostpath-provisioner` because that is the one is installed in Local Environment or use `DirectPV`:

<img width="1840" alt="Screenshot 2023-02-11 at 7 57 12 AM" src="https://user-images.githubusercontent.com/6667358/218259211-3348a12d-55fd-4708-9fc1-c2638c4ea5f1.png">

* `spec.pools.volumeClaimTemplate.spec.storageClassName`

```yaml
spec:
  pools:
  - affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
            - key: v1.min.io/tenant
              operator: In
              values:
              - my-temporal-tenant
            - key: v1.min.io/pool
              operator: In
              values:
              - pool-0
          topologyKey: kubernetes.io/hostname
    name: pool-0
    resources: {}
    servers: 4
    volumeClaimTemplate:
      metadata:
        name: data
      spec:
        accessModes:
        - ReadWriteOnce
        resources:
          requests:
            storage: 1 Gi
        storageClassName: crc-csi-hostpath-provisioner <---- HERE!
```

<img width="1840" alt="Screenshot 2023-02-11 at 7 59 24 AM" src="https://user-images.githubusercontent.com/6667358/218259313-31bc5d0a-326a-41ce-b5f9-8b945bc86bcb.png">

13. Run this line to get the signers:

```sh
oc get secret csr-signer -n openshift-kube-controller-manager-operator -o template='{{ index .data "tls.crt"}}' | base64 -d
```

> Expected output similar to:

```sh
Cesars-MacBook-Pro:~ cniackz$ oc get secret csr-signer -n openshift-kube-controller-manager-operator -o template='{{ index .data "tls.crt"}}' | base64 -d
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIIAVNdvJOhCrQwDQYJKoZIhvcNAQELBQAwUjFQME4GA1UE
AwxHb3BlbnNoaWZ0LWt1YmUtY29udHJvbGxlci1tYW5hZ2VyLW9wZXJhdG9yX2Nz
ci1zaWduZXItc2lnbmVyQDE2NzQwMjYyNzQwHhcNMjMwMjExMTIzODU0WhcNMjMw
MzEzMTIzODU1WjAmMSQwIgYDVQQDDBtrdWJlLWNzci1zaWduZXJfQDE2NzYxMTkx
MzUwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDGXNzhqnClOHlE4tyH
8q0RBs6cCwPfyYESqCJVYnwsPXVvljnPyi3Pnyq4ds7h6FJCxw90BKoUMWROzC1g
dlIXYn4EnfedqudPNOrbgfE0+sUPx7z/TDEcP1meakDFSLC6jDFhHD9Zm5TwPVA2
PZy8trPETLHvg7bIKm3MGmyaQEfqmJu63l/Z+4bviNd8UzICJ6tgoey/kMFjzb5p
CeMxlVlJIehiVvCZza8nnyFwYGPqCxhdqGWnMsbFoRqSJMFTNTVMtD3Q1DFZABlN
Bt8J5lnDbPA1HISH8/jadLm1Cbrsa3E4D8SmtZMSLviOQnPtpbaDcIUXjkEbSpRu
H31BAgMBAAGjYzBhMA4GA1UdDwEB/wQEAwICpDAPBgNVHRMBAf8EBTADAQH/MB0G
A1UdDgQWBBQmtOuf0AuGVipBtRvrmCxvB/j3IDAfBgNVHSMEGDAWgBTo3oG+q1dX
vsKOwjUwkjc8MzBGGDANBgkqhkiG9w0BAQsFAAOCAQEAGVvDmmRMg06bXj7t9Awg
ep+HF5uNiW1ICwtU9Co7Rj2BHzBJx4bkLrNck949SJctXfnVpoL9sb3/+uZ0Az3u
SoQS8Ar+yOB8JZ8+c8serZnp9UAIOsdZT4XRhJnrjney+POhHZHz86qlwzn4VyCN
xemMPErn07ivImD9+nrikW5t/YyBOXRw6q86KCKOd6346Fbp/uEqdwUm2cwSGl8p
JpqbPZboX1JQ0rd97iK6nDdTMtw30d4q6ePz+8n+NEGMhgk4s8/tp1xcqQQiSR1J
5BGDjinwn/TqPtkKe3Z8XF2K5/oNfsQ3cJ8KvhgSTNgXwJzGZEFDNIPBis4xjOUi
XA==
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIDiTCCAnGgAwIBAgIIX4DAQGPOuvswDQYJKoZIhvcNAQELBQAwUjFQME4GA1UE
AwxHb3BlbnNoaWZ0LWt1YmUtY29udHJvbGxlci1tYW5hZ2VyLW9wZXJhdG9yX2Nz
ci1zaWduZXItc2lnbmVyQDE2NzQwMjYyNzQwHhcNMjMwMTE4MDcxNzU0WhcNMjMw
MzE5MDcxNzU1WjBSMVAwTgYDVQQDDEdvcGVuc2hpZnQta3ViZS1jb250cm9sbGVy
LW1hbmFnZXItb3BlcmF0b3JfY3NyLXNpZ25lci1zaWduZXJAMTY3NDAyNjI3NDCC
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAK//l+dC9+TJXbsLwK3J7mmF
msCIzSZ8iC4X5ONnJL55lI8B58NmrpfSde2ch8qsGq7YyzVHXwXyq33QGmb2lu7k
DLjyAyRi3ynJ23ZXhodXgOjbm+PIzmmaVMagfFu2MH1z2Av3CMaps4vSn/XNmIdj
Ch4XNcvslbDSmdo+j1spLwqoIBxq2EJdIzBu+v13elZzNJlDYAYOFW3P8qaegKtA
Z9cDwZeUjLpf4h5yCUfuhY9AaizXLEbfHumK5Xy001y0dNtK7e+tE9mLXDzGhZKt
Zpyb3D8DMcHjumLnwfcbs21WbUCgK3QRydsp3XUqNwsL+LFPyirZWyS23YoPuZ0C
AwEAAaNjMGEwDgYDVR0PAQH/BAQDAgKkMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0O
BBYEFOjegb6rV1e+wo7CNTCSNzwzMEYYMB8GA1UdIwQYMBaAFOjegb6rV1e+wo7C
NTCSNzwzMEYYMA0GCSqGSIb3DQEBCwUAA4IBAQBgtbFJY6mBk1UnGyW9RGzPBjF6
+lLQtGbw8ddjq2/DPE1iMv1IVv7msb8D/8Bj1CwEP05sm3m/RHQ70hafNhuDhGu1
Ck28ILlzz0tl4babySgvNvkC+KnqkINySac/2qYYH+0GEwOi+ytHb7ggCO8AaDbc
uER6Z/5QeC/i5qtxM/8ltaH7G5sBDQZPIPUyv5ig1Y50/Sxr+tD4cJSdvSKk3l+F
+gzjoMlK03ZWnThEJR3+hmaBQZILfXXRy3qQ2dW76p5dno894AJLj1e5AITBIToG
PxeWbL9vhXca2NB4AYaThrLspbpTp56cJGX7l6sLOzcEgtewYjo1Ca10qsJg
-----END CERTIFICATE-----
```

14. In minio-operator namespace create a secret with above certificates:

Take base64 dump of both the certificates above

```sh
$ cat <<EOF>> a.crt
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIIAVNdvJOhCrQwDQYJKoZIhvcNAQELBQAwUjFQME4GA1UE
AwxHb3BlbnNoaWZ0LWt1YmUtY29udHJvbGxlci1tYW5hZ2VyLW9wZXJhdG9yX2Nz
ci1zaWduZXItc2lnbmVyQDE2NzQwMjYyNzQwHhcNMjMwMjExMTIzODU0WhcNMjMw
MzEzMTIzODU1WjAmMSQwIgYDVQQDDBtrdWJlLWNzci1zaWduZXJfQDE2NzYxMTkx
MzUwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDGXNzhqnClOHlE4tyH
8q0RBs6cCwPfyYESqCJVYnwsPXVvljnPyi3Pnyq4ds7h6FJCxw90BKoUMWROzC1g
dlIXYn4EnfedqudPNOrbgfE0+sUPx7z/TDEcP1meakDFSLC6jDFhHD9Zm5TwPVA2
PZy8trPETLHvg7bIKm3MGmyaQEfqmJu63l/Z+4bviNd8UzICJ6tgoey/kMFjzb5p
CeMxlVlJIehiVvCZza8nnyFwYGPqCxhdqGWnMsbFoRqSJMFTNTVMtD3Q1DFZABlN
Bt8J5lnDbPA1HISH8/jadLm1Cbrsa3E4D8SmtZMSLviOQnPtpbaDcIUXjkEbSpRu
H31BAgMBAAGjYzBhMA4GA1UdDwEB/wQEAwICpDAPBgNVHRMBAf8EBTADAQH/MB0G
A1UdDgQWBBQmtOuf0AuGVipBtRvrmCxvB/j3IDAfBgNVHSMEGDAWgBTo3oG+q1dX
vsKOwjUwkjc8MzBGGDANBgkqhkiG9w0BAQsFAAOCAQEAGVvDmmRMg06bXj7t9Awg
ep+HF5uNiW1ICwtU9Co7Rj2BHzBJx4bkLrNck949SJctXfnVpoL9sb3/+uZ0Az3u
SoQS8Ar+yOB8JZ8+c8serZnp9UAIOsdZT4XRhJnrjney+POhHZHz86qlwzn4VyCN
xemMPErn07ivImD9+nrikW5t/YyBOXRw6q86KCKOd6346Fbp/uEqdwUm2cwSGl8p
JpqbPZboX1JQ0rd97iK6nDdTMtw30d4q6ePz+8n+NEGMhgk4s8/tp1xcqQQiSR1J
5BGDjinwn/TqPtkKe3Z8XF2K5/oNfsQ3cJ8KvhgSTNgXwJzGZEFDNIPBis4xjOUi
XA==
-----END CERTIFICATE-----
EOF

$ cat a.crt | base64
```

```sh
$ cat <<EOF>> b.crt
-----BEGIN CERTIFICATE-----
MIIDiTCCAnGgAwIBAgIIX4DAQGPOuvswDQYJKoZIhvcNAQELBQAwUjFQME4GA1UE
AwxHb3BlbnNoaWZ0LWt1YmUtY29udHJvbGxlci1tYW5hZ2VyLW9wZXJhdG9yX2Nz
ci1zaWduZXItc2lnbmVyQDE2NzQwMjYyNzQwHhcNMjMwMTE4MDcxNzU0WhcNMjMw
MzE5MDcxNzU1WjBSMVAwTgYDVQQDDEdvcGVuc2hpZnQta3ViZS1jb250cm9sbGVy
LW1hbmFnZXItb3BlcmF0b3JfY3NyLXNpZ25lci1zaWduZXJAMTY3NDAyNjI3NDCC
ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAK//l+dC9+TJXbsLwK3J7mmF
msCIzSZ8iC4X5ONnJL55lI8B58NmrpfSde2ch8qsGq7YyzVHXwXyq33QGmb2lu7k
DLjyAyRi3ynJ23ZXhodXgOjbm+PIzmmaVMagfFu2MH1z2Av3CMaps4vSn/XNmIdj
Ch4XNcvslbDSmdo+j1spLwqoIBxq2EJdIzBu+v13elZzNJlDYAYOFW3P8qaegKtA
Z9cDwZeUjLpf4h5yCUfuhY9AaizXLEbfHumK5Xy001y0dNtK7e+tE9mLXDzGhZKt
Zpyb3D8DMcHjumLnwfcbs21WbUCgK3QRydsp3XUqNwsL+LFPyirZWyS23YoPuZ0C
AwEAAaNjMGEwDgYDVR0PAQH/BAQDAgKkMA8GA1UdEwEB/wQFMAMBAf8wHQYDVR0O
BBYEFOjegb6rV1e+wo7CNTCSNzwzMEYYMB8GA1UdIwQYMBaAFOjegb6rV1e+wo7C
NTCSNzwzMEYYMA0GCSqGSIb3DQEBCwUAA4IBAQBgtbFJY6mBk1UnGyW9RGzPBjF6
+lLQtGbw8ddjq2/DPE1iMv1IVv7msb8D/8Bj1CwEP05sm3m/RHQ70hafNhuDhGu1
Ck28ILlzz0tl4babySgvNvkC+KnqkINySac/2qYYH+0GEwOi+ytHb7ggCO8AaDbc
uER6Z/5QeC/i5qtxM/8ltaH7G5sBDQZPIPUyv5ig1Y50/Sxr+tD4cJSdvSKk3l+F
+gzjoMlK03ZWnThEJR3+hmaBQZILfXXRy3qQ2dW76p5dno894AJLj1e5AITBIToG
PxeWbL9vhXca2NB4AYaThrLspbpTp56cJGX7l6sLOzcEgtewYjo1Ca10qsJg
-----END CERTIFICATE-----
EOF

$ cat b.crt | base64
```

Use above two base64 dumps and create a secret.yaml as below

```yaml
apiVersion: v1
data:
  tls-a.crt: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURYVENDQWtXZ0F3SUJBZ0lJQVZOZHZKT2hDclF3RFFZSktvWklodmNOQVFFTEJRQXdVakZRTUU0R0ExVUUKQXd4SGIzQmxibk5vYVdaMExXdDFZbVV0WTI5dWRISnZiR3hsY2kxdFlXNWhaMlZ5TFc5d1pYSmhkRzl5WDJOegpjaTF6YVdkdVpYSXRjMmxuYm1WeVFERTJOelF3TWpZeU56UXdIaGNOTWpNd01qRXhNVEl6T0RVMFdoY05Nak13Ck16RXpNVEl6T0RVMVdqQW1NU1F3SWdZRFZRUUREQnRyZFdKbExXTnpjaTF6YVdkdVpYSmZRREUyTnpZeE1Ua3gKTXpVd2dnRWlNQTBHQ1NxR1NJYjNEUUVCQVFVQUE0SUJEd0F3Z2dFS0FvSUJBUURHWE56aHFuQ2xPSGxFNHR5SAo4cTBSQnM2Y0N3UGZ5WUVTcUNKVllud3NQWFZ2bGpuUHlpM1BueXE0ZHM3aDZGSkN4dzkwQktvVU1XUk96QzFnCmRsSVhZbjRFbmZlZHF1ZFBOT3JiZ2ZFMCtzVVB4N3ovVERFY1AxbWVha0RGU0xDNmpERmhIRDlabTVUd1BWQTIKUFp5OHRyUEVUTEh2ZzdiSUttM01HbXlhUUVmcW1KdTYzbC9aKzRidmlOZDhVeklDSjZ0Z29leS9rTUZqemI1cApDZU14bFZsSkllaGlWdkNaemE4bm55RndZR1BxQ3hoZHFHV25Nc2JGb1JxU0pNRlROVFZNdEQzUTFERlpBQmxOCkJ0OEo1bG5EYlBBMUhJU0g4L2phZExtMUNicnNhM0U0RDhTbXRaTVNMdmlPUW5QdHBiYURjSVVYamtFYlNwUnUKSDMxQkFnTUJBQUdqWXpCaE1BNEdBMVVkRHdFQi93UUVBd0lDcERBUEJnTlZIUk1CQWY4RUJUQURBUUgvTUIwRwpBMVVkRGdRV0JCUW10T3VmMEF1R1ZpcEJ0UnZybUN4dkIvajNJREFmQmdOVkhTTUVHREFXZ0JUbzNvRytxMWRYCnZzS093alV3a2pjOE16QkdHREFOQmdrcWhraUc5dzBCQVFzRkFBT0NBUUVBR1Z2RG1tUk1nMDZiWGo3dDlBd2cKZXArSEY1dU5pVzFJQ3d0VTlDbzdSajJCSHpCSng0YmtMck5jazk0OVNKY3RYZm5WcG9MOXNiMy8rdVowQXozdQpTb1FTOEFyK3lPQjhKWjgrYzhzZXJabnA5VUFJT3NkWlQ0WFJoSm5yam5leStQT2hIWkh6ODZxbHd6bjRWeUNOCnhlbU1QRXJuMDdpdkltRDkrbnJpa1c1dC9ZeUJPWFJ3NnE4NktDS09kNjM0NkZicC91RXFkd1VtMmN3U0dsOHAKSnBxYlBaYm9YMUpRMHJkOTdpSzZuRGRUTXR3MzBkNHE2ZVB6KzhuK05FR01oZ2s0czgvdHAxeGNxUVFpU1IxSgo1QkdEamlud24vVHFQdGtLZTNaOFhGMks1L29OZnNRM2NKOEt2aGdTVE5nWHdKekdaRUZETklQQmlzNHhqT1VpClhBPT0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQ==
  tls-b.crt: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURpVENDQW5HZ0F3SUJBZ0lJWDREQVFHUE91dnN3RFFZSktvWklodmNOQVFFTEJRQXdVakZRTUU0R0ExVUUKQXd4SGIzQmxibk5vYVdaMExXdDFZbVV0WTI5dWRISnZiR3hsY2kxdFlXNWhaMlZ5TFc5d1pYSmhkRzl5WDJOegpjaTF6YVdkdVpYSXRjMmxuYm1WeVFERTJOelF3TWpZeU56UXdIaGNOTWpNd01URTRNRGN4TnpVMFdoY05Nak13Ck16RTVNRGN4TnpVMVdqQlNNVkF3VGdZRFZRUURERWR2Y0dWdWMyaHBablF0YTNWaVpTMWpiMjUwY205c2JHVnkKTFcxaGJtRm5aWEl0YjNCbGNtRjBiM0pmWTNOeUxYTnBaMjVsY2kxemFXZHVaWEpBTVRZM05EQXlOakkzTkRDQwpBU0l3RFFZSktvWklodmNOQVFFQkJRQURnZ0VQQURDQ0FRb0NnZ0VCQUsvL2wrZEM5K1RKWGJzTHdLM0o3bW1GCm1zQ0l6U1o4aUM0WDVPTm5KTDU1bEk4QjU4Tm1ycGZTZGUyY2g4cXNHcTdZeXpWSFh3WHlxMzNRR21iMmx1N2sKRExqeUF5UmkzeW5KMjNaWGhvZFhnT2pibStQSXptbWFWTWFnZkZ1Mk1IMXoyQXYzQ01hcHM0dlNuL1hObUlkagpDaDRYTmN2c2xiRFNtZG8rajFzcEx3cW9JQnhxMkVKZEl6QnUrdjEzZWxaek5KbERZQVlPRlczUDhxYWVnS3RBClo5Y0R3WmVVakxwZjRoNXlDVWZ1aFk5QWFpelhMRWJmSHVtSzVYeTAwMXkwZE50SzdlK3RFOW1MWER6R2haS3QKWnB5YjNEOERNY0hqdW1MbndmY2JzMjFXYlVDZ0szUVJ5ZHNwM1hVcU53c0wrTEZQeWlyWld5UzIzWW9QdVowQwpBd0VBQWFOak1HRXdEZ1lEVlIwUEFRSC9CQVFEQWdLa01BOEdBMVVkRXdFQi93UUZNQU1CQWY4d0hRWURWUjBPCkJCWUVGT2plZ2I2clYxZSt3bzdDTlRDU056d3pNRVlZTUI4R0ExVWRJd1FZTUJhQUZPamVnYjZyVjFlK3dvN0MKTlRDU056d3pNRVlZTUEwR0NTcUdTSWIzRFFFQkN3VUFBNElCQVFCZ3RiRkpZNm1CazFVbkd5VzlSR3pQQmpGNgorbExRdEdidzhkZGpxMi9EUEUxaU12MUlWdjdtc2I4RC84QmoxQ3dFUDA1c20zbS9SSFE3MGhhZk5odURoR3UxCkNrMjhJTGx6ejB0bDRiYWJ5U2d2TnZrQytLbnFrSU55U2FjLzJxWVlIKzBHRXdPaSt5dEhiN2dnQ084QWFEYmMKdUVSNlovNVFlQy9pNXF0eE0vOGx0YUg3RzVzQkRRWlBJUFV5djVpZzFZNTAvU3hyK3RENGNKU2R2U0trM2wrRgorZ3pqb01sSzAzWlduVGhFSlIzK2htYUJRWklMZlhYUnkzcVEyZFc3NnA1ZG5vODk0QUpMajFlNUFJVEJJVG9HClB4ZVdiTDl2aFhjYTJOQjRBWWFUaHJMc3BicFRwNTZjSkdYN2w2c0xPemNFZ3Rld1lqbzFDYTEwcXNKZwotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0t
kind: Secret
metadata:
  name: minio-operator-openshift-signer
  namespace: minio-operator
```

```sh
oc apply -f secret.yaml
```

<img width="1840" alt="Screenshot 2023-02-11 at 8 15 43 AM" src="https://user-images.githubusercontent.com/6667358/218260007-982f2d46-f423-4030-a1ac-c90a10aad37f.png">

15. Change your Operator Deployment and mount the secret:

* Read: https://kubernetes.io/docs/concepts/configuration/secret/
* `volumeMounts` is under the container, `volumes` is under the spec, the idea is that container should mount the volume that contains the secret and remember the secret is nothing but the certificates. So at the end, all we want is to have `/etc/ssl/certs` populated with the certificates we got from OpenShift to trust the signer.
* Use `oc edit deployment//minio-operator -n minio-operator` to add/edit below details for the deployment

```yaml
          volumeMounts:
            - name: foo
              mountPath: /etc/ssl/certs
          terminationMessagePolicy: File
          image: 'minio/operator:v4.5.8'
      serviceAccount: minio-operator
      volumes:
        - name: foo
          secret:
            secretName: minio-operator-openshift-signer
            defaultMode: 420
      dnsPolicy: ClusterFirst
```

You may need to restart the minio operator pod after these changes to make sure certificates are mounted in the pod. Delete the pod using below command and it would get re-created

```sh
oc delete pods/minio-operator-6c5675c87c-pl7sk -n minio-operator
```

<img width="1840" alt="Screenshot 2023-02-11 at 8 22 31 AM" src="https://user-images.githubusercontent.com/6667358/218260255-a2f802a8-a420-4469-898e-c12211da167a.png">

16. Notice users were provisioned because Operator Trust the certificate and it is initialized:

<img width="1840" alt="Screenshot 2023-02-11 at 8 27 04 AM" src="https://user-images.githubusercontent.com/6667358/218260464-c92fd1e9-2cfa-4e05-9224-b79a32df0e22.png">

<img width="1840" alt="Screenshot 2023-02-11 at 8 27 14 AM" src="https://user-images.githubusercontent.com/6667358/218260471-9507aa9d-d151-4115-8f0c-2c6291e807f9.png">

Thank you Daniel Valdivia for this finding!!!!

### Additional information:

* If you don't want to mount the volume there is an easier solution, just create `operator-ca-tls` secret under `minio-operator` namespace and Operator code will pick it up for you, when it is appended to the `rootCAs`, it will trust the signer:

*FILE: `/Users/cniackz/operator/pkg/controller/cluster/operator.go`

```go
	// Custom ca certificate to be used by operator
	operatorCATLSCert, err := c.kubeClientSet.CoreV1().Secrets(miniov2.GetNSFromFile()).Get(context.Background(), OperatorCATLSSecretName, metav1.GetOptions{})
	if err == nil && operatorCATLSCert != nil {
		if val, ok := operatorCATLSCert.Data["tls.crt"]; ok {
			rootCAs.AppendCertsFromPEM(val)
		}
		if val, ok := operatorCATLSCert.Data["ca.crt"]; ok {
			rootCAs.AppendCertsFromPEM(val)
		}
		if val, ok := operatorCATLSCert.Data["public.crt"]; ok {
			rootCAs.AppendCertsFromPEM(val)
		}
	}
```

* Finally there is a solution in place: https://github.com/minio/operator/pull/1450 when this get merged, this issue will not longer require manual intervention.