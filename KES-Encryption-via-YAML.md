### Objective:

Working example to deploy KES and MinIO in k8s using YAMLs.

### Important part:

* Make sure to provide proper `approle`:

```yaml
        approle:
          id: cf63b662-523c-2f24-c313-ad753ec72a98
          secret: 6e3c08f0-d0c7-421c-27e7-acd7ed011b9c
```

* Apply the namespace, the tenant and the 3 secrets (ALL OF THEM ARE NEEDED) -> 5 YAMLs in Total.

### Steps:

1. Delete cluster

```sh
kind delete clusters kind
```

2. Create new cluster:

```sh
echo "# four node (two workers) cluster config
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
  - role: worker" > kind-config.yaml
kind create cluster --config kind-config.yaml
```

3. Install Operator:

```sh
kubectl apply -k github.com/minio/operator/
```

<img width="1840" alt="Screenshot 2022-11-28 at 6 08 31 PM" src="https://user-images.githubusercontent.com/6667358/204406662-8a4fa8ce-1d64-44e0-bd6b-9851e657f60b.png">

4. Deploy vault:

```sh
kubectl apply -f ~/operator/examples/vault/deployment.yaml
```

5. Wait for vault to be ready:

```sh
kubectl wait --namespace default \
	--for=condition=ready pod \
	--selector=app=vault \
	--timeout=120s
```

6. Get Vault Token:

```sh
VAULT_ROOT_TOKEN=$(kubectl logs -l app=vault | grep "Root Token: " | sed -e "s/Root Token: //g")
```

> You should see:

```sh
$ VAULT_ROOT_TOKEN=$(kubectl logs -l app=vault | grep "Root Token: " | sed -e "s/Root Token: //g")
$ echo $VAULT_ROOT_TOKEN
hvs.llM5QYQF9Cg10SowEudvf2j5
```

7. Run below command:

```sh
kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault auth enable approle'
```

> You should see:

```sh
$ kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault auth enable approle'
Success! Enabled approle auth method at: approle/
```

8. Run this command:

```sh
kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault secrets enable kv'
```

> You should see:

```sh
$ kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault secrets enable kv'
Success! Enabled the kv secrets engine at: kv/
```

9. copy kes file

```sh
kubectl cp ~/operator/examples/vault/kes-policy.hcl $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}'):/kes-policy.hcl
```

10. Run:

```sh
kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault policy write kes-policy /kes-policy.hcl'
```

> You should see:

```sh
$ kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault policy write kes-policy /kes-policy.hcl'
Success! Uploaded policy: kes-policy
```

11. Run:

```sh
kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault write auth/approle/role/kes-role token_num_uses=0 secret_id_num_uses=0 period=5m policies=kes-policy'
```

> You should see:

```sh
$ kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault write auth/approle/role/kes-role token_num_uses=0 secret_id_num_uses=0 period=5m policies=kes-policy'
Success! Data written to: auth/approle/role/kes-role
```

12. Get Role ID:

```sh
ROLE_ID=$(kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault read auth/approle/role/kes-role/role-id' | grep "role_id    " | sed -e "s/role_id    //g")
```

> You should see:

```sh
$ echo $ROLE_ID
003ea2c3-983d-e283-1f93-0c6baa2a710e
```

13. Get secret id:

```sh
SECRET_ID=$(kubectl exec $(kubectl get pods -l app=vault  | grep -v NAME | awk '{print $1}') -- sh -c 'VAULT_TOKEN='$VAULT_ROOT_TOKEN' VAULT_ADDR="http://127.0.0.1:8200" vault write -f auth/approle/role/kes-role/secret-id' | grep "secret_id             " | sed -e "s/secret_id             //g")
```

> You should see:

```sh
$ echo $SECRET_ID
0f4289bd-6fb0-4271-483f-0c7d0d1cce44
```

14. Port forward Operator and access it:

```sh
kubectl -n minio-operator port-forward svc/console 9090
```

15. Apply the secret:

```sh
yq e 'select(.kind == "Secret")' "/Users/cniackz/operator/resources/base/console-ui.yaml" > tmp.yaml
kubectl apply -f tmp.yaml
```

16. Get the token

```sh
SA_TOKEN=$(kubectl -n minio-operator  get secret console-sa-secret -o jsonpath="{.data.token}" | base64 --decode)
    echo "SA_TOKEN: ${SA_TOKEN}"
```

17. Get the cookie:

```
COOKIE=$(curl 'http://localhost:9090/api/v1/login/operator' -X POST -H 'Content-Type: application/json' --data-raw '{"jwt":"'$SA_TOKEN'"}' -i | grep "Set-Cookie: token=" | sed -e "s/Set-Cookie: token=//g" | awk -F ';' '{print $1}')
```

18. Apply `kes-configuration.yaml`:

```sh
echo "apiVersion: v1
kind: Secret
metadata:
  name: kes-tenant-secret-kes-configuration
  namespace: default
  uid: 62bd80c5-d94d-4b6b-9fa2-06b346d2f39d
  resourceVersion: '1084'
  creationTimestamp: '2022-11-29T14:29:22Z'
  labels:
    v1.min.io/tenant: kes-tenant
  managedFields:
    - manager: console
      operation: Update
      apiVersion: v1
      time: '2022-11-29T14:29:22Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:data:
          .: {}
          f:server-config.yaml: {}
        f:immutable: {}
        f:metadata:
          f:labels:
            .: {}
            f:v1.min.io/tenant: {}
        f:type: {}
  selfLink: /api/v1/namespaces/default/secrets/kes-tenant-secret-kes-configuration
immutable: true
type: Opaque
stringData:
  server-config.yaml: |-
    address: 0.0.0.0:7373
    root: disabled
    tls:
      key: /tmp/kes/server.key
      cert: /tmp/kes/server.crt
    policy:
      default-policy:
        paths:
        - /v1/key/create/my-minio-key
        - /v1/key/generate/my-minio-key
        - /v1/key/decrypt/my-minio-key
        identities:
        - \${MINIO_KES_IDENTITY}
    cache:
      expiry:
        any: 5m0s
        unused: 20s
    log:
      error: "on"
      audit: "off"
    keys:
      vault:
        endpoint: http://vault.default.svc.cluster.local:8200
        prefix: my-minio
        approle:
          id: ${ROLE_ID}
          secret: ${SECRET_ID}
        status: {}" > kes-configuration.yaml
k apply -f kes-configuration.yaml
```

19. Apply `kes-env.yaml`:

```sh
echo "apiVersion: v1
kind: Secret
metadata:
  name: kes-tenant-env-configuration
  namespace: default
  uid: c89ddc64-a723-41cf-8a8d-8ecd0d8c88d8
  resourceVersion: '1085'
  creationTimestamp: '2022-11-29T14:29:22Z'
  labels:
    v1.min.io/tenant: kes-tenant
  managedFields:
    - manager: console
      operation: Update
      apiVersion: v1
      time: '2022-11-29T14:29:22Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:data:
          .: {}
          f:config.env: {}
        f:metadata:
          f:labels:
            .: {}
            f:v1.min.io/tenant: {}
        f:type: {}
  selfLink: /api/v1/namespaces/default/secrets/kes-tenant-env-configuration
type: Opaque
stringData:
  config.env: |-
    export MINIO_BROWSER=\"on\"
    export MINIO_ROOT_USER=\"WHNXZOGKN5IQIPQD\"
    export MINIO_ROOT_PASSWORD=\"4IJJVSFGVCJV4X2HGRK1K04KCLRIWT1Q\"
    export MINIO_STORAGE_CLASS_STANDARD=\"EC:2\"" > kes-env.yaml
k apply -f kes-env.yaml
```

20. Apply `kes-console.yaml`:

```sh
echo "apiVersion: v1
kind: Secret
metadata:
  name: kes-tenant-user-0
  namespace: default
  uid: 08f62e3e-3ac1-4199-af46-9ee7a0cc4e15
  resourceVersion: '1083'
  creationTimestamp: '2022-11-29T14:29:22Z'
  labels:
    v1.min.io/tenant: kes-tenant
  managedFields:
    - manager: console
      operation: Update
      apiVersion: v1
      time: '2022-11-29T14:29:22Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:data:
          .: {}
          f:CONSOLE_ACCESS_KEY: {}
          f:CONSOLE_SECRET_KEY: {}
        f:immutable: {}
        f:metadata:
          f:labels:
            .: {}
            f:v1.min.io/tenant: {}
        f:type: {}
  selfLink: /api/v1/namespaces/default/secrets/kes-tenant-user-0
immutable: true
type: Opaque
data:
  CONSOLE_ACCESS_KEY: Y29uc29sZQ==
  CONSOLE_SECRET_KEY: Y29uc29sZTEyMw==" > kes-console.yaml
k apply -f kes-console.yaml
```

21. Apply `kes-tenant.yaml`:

```sh
echo "apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  generation: 2
  name: kes-tenant
  namespace: default
spec:
  certConfig:
    commonName: '*.kes-tenant-hl.default.svc.cluster.local'
    dnsNames:
    - kes-tenant-pool-0-{0...3}.kes-tenant-hl.default.svc.cluster.local
    organizationName:
    - system:nodes
  configuration:
    name: kes-tenant-env-configuration
  credsSecret:
    name: kes-tenant-secret
  exposeServices:
    console: true
    minio: true
  image: minio/minio:RELEASE.2022-11-26T22-43-32Z
  imagePullPolicy: IfNotPresent
  imagePullSecret: {}
  kes:
    image: minio/kes:v0.17.6
    imagePullPolicy: IfNotPresent
    kesSecret:
      name: kes-tenant-secret-kes-configuration
    keyName: my-minio-key
    replicas: 1
    resources: {}
    securityContext:
      fsGroup: 1000
      fsGroupChangePolicy: Always
      runAsGroup: 1000
      runAsNonRoot: true
      runAsUser: 1000
  mountPath: /export
  podManagementPolicy: Parallel
  pools:
  - affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
            - key: v1.min.io/tenant
              operator: In
              values:
              - kes-tenant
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
            storage: \"26843545600\"
        storageClassName: standard
      status: {}
    volumesPerServer: 1
  prometheus:
    diskCapacityGB: 5
    image: quay.io/prometheus/prometheus:latest
    initimage: busybox:1.33.1
    resources: {}
    sidecarimage: alpine
  requestAutoCert: true
  users:
  - name: kes-tenant-user-0" > kes-tenant.yaml
k apply -f kes-tenant.yaml
```

22. Go thru these stages:

<img width="1840" alt="Screenshot 2022-11-29 at 9 09 25 AM" src="https://user-images.githubusercontent.com/6667358/204566312-d31637f5-32d6-41df-b486-969f61975e37.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 30 32 AM" src="https://user-images.githubusercontent.com/6667358/204571863-6a1e73c2-7bf8-4da5-9cc8-e7bb1033a173.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 12 38 AM" src="https://user-images.githubusercontent.com/6667358/204567126-000e144a-9b6d-4e78-872f-e5ff1c696bb0.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 31 30 AM" src="https://user-images.githubusercontent.com/6667358/204572138-ef9e56ec-841b-4d06-b72e-04bffb82731b.png">

<img width="1840" alt="Screenshot 2022-11-29 at 8 47 00 AM" src="https://user-images.githubusercontent.com/6667358/204560447-e1764c4e-1bf9-4f1a-acb0-f7b974539431.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 32 02 AM" src="https://user-images.githubusercontent.com/6667358/204572277-451bc8ae-a61a-4512-bb5d-315ee1958a19.png">

<img width="1840" alt="image" src="https://user-images.githubusercontent.com/6667358/204560689-3c058883-db1c-4c6f-9e6c-f09a0003dbd6.png">

<img width="1840" alt="Screenshot 2022-11-29 at 8 48 19 AM" src="https://user-images.githubusercontent.com/6667358/204560794-5757448c-c0c1-44b2-b59f-d93de4e1e4ec.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 13 31 AM" src="https://user-images.githubusercontent.com/6667358/204567359-ffacaffb-42aa-4c9f-8853-eb3206ed0b8d.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 15 18 AM" src="https://user-images.githubusercontent.com/6667358/204567794-2f6e4c50-60a2-4ce0-a5fd-77fa10931c72.png">

<img width="1840" alt="Screenshot 2022-11-29 at 9 33 24 AM" src="https://user-images.githubusercontent.com/6667358/204572642-52fc8909-18ab-4d45-8ec3-59ec2f9cb395.png">

23. Access Console and see the buckets:

```sh
k port-forward svc/kes-tenant-console 9443 -n default
```

* https://localhost:9443/buckets

<img width="1840" alt="Screenshot 2022-11-29 at 9 41 30 AM" src="https://user-images.githubusercontent.com/6667358/204574732-a798b33e-229c-405e-804c-cf662eb7f859.png">

### Additional Information:

* Files if needed:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: kes-tenant-secret-kes-configuration
  namespace: default
  uid: 62bd80c5-d94d-4b6b-9fa2-06b346d2f39d
  resourceVersion: '1084'
  creationTimestamp: '2022-11-29T14:29:22Z'
  labels:
    v1.min.io/tenant: kes-tenant
  managedFields:
    - manager: console
      operation: Update
      apiVersion: v1
      time: '2022-11-29T14:29:22Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:data:
          .: {}
          f:server-config.yaml: {}
        f:immutable: {}
        f:metadata:
          f:labels:
            .: {}
            f:v1.min.io/tenant: {}
        f:type: {}
  selfLink: /api/v1/namespaces/default/secrets/kes-tenant-secret-kes-configuration
immutable: true
type: Opaque
stringData:
  server-config.yaml: |-
    address: 0.0.0.0:7373
    root: disabled
    tls:
      key: /tmp/kes/server.key
      cert: /tmp/kes/server.crt
    policy:
      default-policy:
        paths:
        - /v1/key/create/my-minio-key
        - /v1/key/generate/my-minio-key
        - /v1/key/decrypt/my-minio-key
        identities:
        - ${MINIO_KES_IDENTITY}
    cache:
      expiry:
        any: 5m0s
        unused: 20s
    log:
      error: "on"
      audit: "off"
    keys:
      vault:
        endpoint: http://vault.default.svc.cluster.local:8200
        prefix: my-minio
        approle:
          id: cf63b662-523c-2f24-c313-ad753ec72a98
          secret: 6e3c08f0-d0c7-421c-27e7-acd7ed011b9c
        status: {}

```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: kes-tenant-env-configuration
  namespace: default
  uid: c89ddc64-a723-41cf-8a8d-8ecd0d8c88d8
  resourceVersion: '1085'
  creationTimestamp: '2022-11-29T14:29:22Z'
  labels:
    v1.min.io/tenant: kes-tenant
  managedFields:
    - manager: console
      operation: Update
      apiVersion: v1
      time: '2022-11-29T14:29:22Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:data:
          .: {}
          f:config.env: {}
        f:metadata:
          f:labels:
            .: {}
            f:v1.min.io/tenant: {}
        f:type: {}
  selfLink: /api/v1/namespaces/default/secrets/kes-tenant-env-configuration
type: Opaque
stringData:
  config.env: |-
    export MINIO_BROWSER="on"
    export MINIO_ROOT_USER="WHNXZOGKN5IQIPQD"
    export MINIO_ROOT_PASSWORD="4IJJVSFGVCJV4X2HGRK1K04KCLRIWT1Q"
    export MINIO_STORAGE_CLASS_STANDARD="EC:2"

```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: kes-tenant-user-0
  namespace: default
  uid: 08f62e3e-3ac1-4199-af46-9ee7a0cc4e15
  resourceVersion: '1083'
  creationTimestamp: '2022-11-29T14:29:22Z'
  labels:
    v1.min.io/tenant: kes-tenant
  managedFields:
    - manager: console
      operation: Update
      apiVersion: v1
      time: '2022-11-29T14:29:22Z'
      fieldsType: FieldsV1
      fieldsV1:
        f:data:
          .: {}
          f:CONSOLE_ACCESS_KEY: {}
          f:CONSOLE_SECRET_KEY: {}
        f:immutable: {}
        f:metadata:
          f:labels:
            .: {}
            f:v1.min.io/tenant: {}
        f:type: {}
  selfLink: /api/v1/namespaces/default/secrets/kes-tenant-user-0
immutable: true
type: Opaque
data:
  CONSOLE_ACCESS_KEY: Y29uc29sZQ==
  CONSOLE_SECRET_KEY: Y29uc29sZTEyMw==

```

```yaml
apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"minio.min.io/v2","kind":"Tenant","metadata":{"annotations":{},"creationTimestamp":"2022-11-29T14:29:22Z","generation":1,"name":"kes-tenant","namespace":"default","resourceVersion":"2157","uid":"d781a3b4-4aa8-4952-b07c-acdc52e8e113"},"scheduler":{"name":""},"spec":{"configuration":{"name":"kes-tenant-env-configuration"},"credsSecret":{"name":"kes-tenant-secret"},"exposeServices":{"console":true,"minio":true},"image":"minio/minio:RELEASE.2022-11-26T22-43-32Z","imagePullSecret":{},"kes":{"image":"minio/kes:v0.17.6","kesSecret":{"name":"kes-tenant-secret-kes-configuration"},"replicas":1,"resources":{},"securityContext":{"fsGroup":1000,"fsGroupChangePolicy":"Always","runAsGroup":1000,"runAsNonRoot":true,"runAsUser":1000}},"log":{"audit":{"diskCapacityGB":5},"db":{"resources":{},"volumeClaimTemplate":{"metadata":{"name":"kes-tenant-log"},"spec":{"accessModes":["ReadWriteOnce"],"resources":{"requests":{"storage":"5368709120"}}},"status":{}}},"image":"minio/operator:dev","resources":{}},"mountPath":"/export","pools":[{"affinity":{"podAntiAffinity":{"requiredDuringSchedulingIgnoredDuringExecution":[{"labelSelector":{"matchExpressions":[{"key":"v1.min.io/tenant","operator":"In","values":["kes-tenant"]},{"key":"v1.min.io/pool","operator":"In","values":["pool-0"]}]},"topologyKey":"kubernetes.io/hostname"}]}},"name":"pool-0","resources":{},"servers":4,"volumeClaimTemplate":{"metadata":{"name":"data"},"spec":{"accessModes":["ReadWriteOnce"],"resources":{"requests":{"storage":"26843545600"}},"storageClassName":"standard"},"status":{}},"volumesPerServer":1}],"prometheus":{"diskCapacityGB":5,"resources":{}},"requestAutoCert":true,"users":[{"name":"kes-tenant-user-0"}]},"status":{"availableReplicas":0,"certificates":{"autoCertEnabled":true},"currentState":"Waiting for Log Search Pods to be ready","drivesOnline":4,"healthStatus":"green","pools":[{"legacySecurityContext":false,"ssName":"kes-tenant-pool-0","state":"PoolInitialized"}],"revision":0,"syncVersion":"v4.5","usage":{"capacity":118908764160,"rawCapacity":107374182400,"rawUsage":73701588992},"writeQuorum":3}}
  creationTimestamp: "2022-11-29T15:09:14Z"
  generation: 2
  name: kes-tenant
  namespace: default
  resourceVersion: "3105"
  uid: 56f27e40-671d-4770-ac9f-bcf9974cb5d9
scheduler:
  name: ""
spec:
  certConfig:
    commonName: '*.kes-tenant-hl.default.svc.cluster.local'
    dnsNames:
    - kes-tenant-pool-0-{0...3}.kes-tenant-hl.default.svc.cluster.local
    organizationName:
    - system:nodes
  configuration:
    name: kes-tenant-env-configuration
  credsSecret:
    name: kes-tenant-secret
  exposeServices:
    console: true
    minio: true
  image: minio/minio:RELEASE.2022-11-26T22-43-32Z
  imagePullPolicy: IfNotPresent
  imagePullSecret: {}
  kes:
    image: minio/kes:v0.17.6
    imagePullPolicy: IfNotPresent
    kesSecret:
      name: kes-tenant-secret-kes-configuration
    keyName: my-minio-key
    replicas: 1
    resources: {}
    securityContext:
      fsGroup: 1000
      fsGroupChangePolicy: Always
      runAsGroup: 1000
      runAsNonRoot: true
      runAsUser: 1000
  mountPath: /export
  podManagementPolicy: Parallel
  pools:
  - affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchExpressions:
            - key: v1.min.io/tenant
              operator: In
              values:
              - kes-tenant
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
            storage: "26843545600"
        storageClassName: standard
      status: {}
    volumesPerServer: 1
  prometheus:
    diskCapacityGB: 5
    image: quay.io/prometheus/prometheus:latest
    initimage: busybox:1.33.1
    resources: {}
    sidecarimage: alpine
  requestAutoCert: true
  users:
  - name: kes-tenant-user-0

```