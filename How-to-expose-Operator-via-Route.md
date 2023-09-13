### Steps:

1. Create Route:

<img width="1840" alt="Screenshot 2023-09-13 at 1 47 03 PM" src="https://github.com/cniackz/public/assets/6667358/01b6796e-894d-4aeb-8848-bdcd36f0cbd0">

2. Set a Name

3. Select `console` Service

4. Select target port as 9090 to 9090 using TCP

5. Click Create:

<img width="1840" alt="Screenshot 2023-09-13 at 1 48 22 PM" src="https://github.com/cniackz/public/assets/6667358/b26a6212-bb7f-4b0c-8a4a-975b739b3e8e">

6. Click over location:

<img width="1840" alt="Screenshot 2023-09-13 at 1 48 44 PM" src="https://github.com/cniackz/public/assets/6667358/6701d0ac-54fa-4037-87ab-73b379ec1e17">

7. It will show you Operator UI:

<img width="1840" alt="Screenshot 2023-09-13 at 1 49 03 PM" src="https://github.com/cniackz/public/assets/6667358/51e6a12c-b919-4df3-891c-8168637179a7">

8. Get the Token:

```sh
function JWTOperator() {
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: console-sa-secret
  namespace: minio-operator
  annotations:
    kubernetes.io/service-account.name: console-sa
type: kubernetes.io/service-account-token
EOF
SA_TOKEN=$(kubectl -n minio-operator  get secret console-sa-secret -o jsonpath="{.data.token}" | base64 --decode)
echo ""
echo ""
echo ""
echo $SA_TOKEN
echo ""
echo ""
echo ""
}
```

```
$ JWTOperator
secret/console-sa-secret configured



eyJhbGciOiJSUzI1NiIsImtpZCI6IjQxNWU4VjliZGc4RFhSejlYSmtSZkEwc0k3V0ZYanN5X0RUM3oyUzlpajgifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJtaW5pby1vcGVyYXRvciIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJjb25zb2xlLXNhLXNlY3JldCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJjb25zb2xlLXNhIiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQudWlkIjoiNTE1MjZmMDItODk1MS00ZmQyLTg1N2QtNjRjNjZkODAwYzhjIiwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50Om1pbmlvLW9wZXJhdG9yOmNvbnNvbGUtc2EifQ.Hk3aDvNMMCijry7mAcGDVp2Lt74sDglAjjzsrFfIkfAAdAD61PGtlX0CBuCFv4yZavx4kI75sPW-59ngRb7UHfl7xD_5Gc77yUp_0zmxQWrxMvP_l6j6crlzW57TMhMkKrDQCDBEUekWIxi29X730QFIfGjKMalVZ0Am5Ka2QusjvS0yTDF9thnzY1MFD7eeRRyR3z8nfpeL24XLjPQWj3ACdvvzIVjKA4QPDB1IWhSUnWD5vWulKYosqmOA5o9e8TTN6yVgLpmtAzOhJkIqKLEtaaQ0B3qIJ86iiG0d5GgO6hh11Y07xWyjMvogidBzlhXROFeU2l66cN_eudU-dw_atg1ZjrVHeoP-j3Q4LDeQuh5zjkv5TYADY3FJWA_OVH8pWWAzRzm7FydWeDIabPQAbz71PXk_SiO3y0nOiOHA1uRzqfEoV2hYZMAAa1DsjM77ilNL7GI9L72BSza0rHj1K2YKC3SLaYE-iaHYfpliqC8SWvz19qO5U3V32j1HaeOINzSVcGhQN0oMr2c3U0EI71AL9BVZjZTRCbX2kePxFuuqeSEHKQ23qm5lcz4-ONDFkaYAYFcAS_HMz9R3HpJzuRbzTIP8lAbhT5mae2WM9QIv9RvoMQaaonRDhemmcKFpAcBnOXtNnFbFwaTic6Xxq8lP7I6Ej52T1H0AthE
```

9. Login:

<img width="1840" alt="Screenshot 2023-09-13 at 1 50 01 PM" src="https://github.com/cniackz/public/assets/6667358/2f34357d-8769-431c-9292-bb5e2a47858b">

