### Objective:

To show how to run WARP in k8s environment.

### Documentation:

* https://github.com/minio/warp/tree/master/k8s

### Steps:

1. Deploy the WARP Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: warp
  namespace: <namespace>
  labels:
    app: warp
spec:
  publishNotReadyAddresses: true
  clusterIP: None
  ports:
    - port: 7761
      name: warp
  selector:
    app: warp
```

2. Deploy the WARP Clients:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: warp
  namespace: <namespace>
  labels:
    app: warp
spec:
  serviceName: warp
  podManagementPolicy: Parallel
  replicas: 4
  selector:
    matchLabels:
      app: warp
  template:
    metadata:
      name: warp
      labels:
        app: warp
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - warp
              topologyKey: "kubernetes.io/hostname"
      containers:
        - name: warp
          image: "minio/warp:latest"
          imagePullPolicy: Always
          args:
            - client
          ports:
            - name: http
              containerPort: 7761
```

3. Deploy the WARP Job:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: warp-job
  namespace: <namespace>
spec:
  template:
    spec:
      containers:
      - name: warp-job
        env:
          - name: WARP_ACCESS_KEY
            value: "<MINIO-USER>"
          - name: WARP_SECRET_KEY
            value: "<MINIO-PASSWORD>"
        image: "minio/warp:latest"
        imagePullPolicy: Always
        args: [ "get", "--tls", "--bucket", "benchmark-bucket", "--warp-client", "warp-{0...3}.warp.<namespace>.svc.cluster.local:7761", "--host", "<look-at-example-below>", "--concurrent", "64", "--obj.size", "32MiB" ]
      restartPolicy: Never
  backoffLimit: 4

```

* `--tls` is used because we are using TLS in this MinIO Example.
* For the `--host` flag, use the headless service to talk to MinIO, for example:

```

### --host flag should have 4 entries:

mavenir-testing-february-pool-0-{0...3}.mavenir-testing-february-hl.mavenir-february.svc.cluster.local:9000
--------------------------------------- --------------------------- ----------------                   ----
                |                                    |                      |                            |
                |                                    |                      |                            |____ Port of the headless Service.
                |                                    |                      |
                |                                    |                      |___ NameSpace
                |____ Name of the Pods               |
                                                     |______ Name of the Headless Service
```

4. Once Job is completed, get the log:

```
warp: Connecting to ws://warp-0.warp.<namespace>.svc.cluster.local:7761/ws
warp: Client 192.168.93.102:7761 connected...
warp: Connecting to ws://warp-1.warp.<namespace>.svc.cluster.local:7761/ws
warp: Client 192.168.239.254:7761 connected...
warp: Connecting to ws://warp-2.warp.<namespace>.svc.cluster.local:7761/ws
warp: Client 192.168.13.217:7761 connected...
warp: Connecting to ws://warp-3.warp.<namespace>.svc.cluster.local:7761/ws
warp: Client 192.168.177.0:7761 connected...
warp: All clients connected...
warp: Requesting stage prepare start...
warp: Client 192.168.13.217:7761: Requested stage prepare start...
warp: Client 192.168.93.102:7761: Requested stage prepare start...
warp: Client 192.168.177.0:7761: Requested stage prepare start...
warp: Client 192.168.239.254:7761: Requested stage prepare start...
warp: Client 192.168.13.217:7761: Finished stage prepare...
warp: Client 192.168.93.102:7761: Finished stage prepare...
warp: Client 192.168.177.0:7761: Finished stage prepare...
warp: Client 192.168.239.254:7761: Finished stage prepare...
warp: All clients prepared...
warp: Requesting stage benchmark start...
warp: Client 192.168.93.102:7761: Requested stage benchmark start...
warp: Client 192.168.177.0:7761: Requested stage benchmark start...
warp: Client 192.168.239.254:7761: Requested stage benchmark start...
warp: Client 192.168.13.217:7761: Requested stage benchmark start...
warp: Running benchmark on all clients...
warp: Client 192.168.93.102:7761: Finished stage benchmark...
warp: Client 192.168.13.217:7761: Finished stage benchmark...
warp: Client 192.168.239.254:7761: Finished stage benchmark...
warp: Client 192.168.177.0:7761: Finished stage benchmark...
warp: Done. Downloading operations...
warp: Downloading operations...
warp: Client 192.168.239.254:7761: Operations downloaded.
warp: Client 192.168.177.0:7761: Operations downloaded.
warp: Client 192.168.93.102:7761: Operations downloaded.
warp: Client 192.168.13.217:7761: Operations downloaded.
warp: Benchmark data written to "warp-remote-2023-07-20[131723]-PrD2.csv.zst"


----------------------------------------
Operation: PUT. Concurrency: 256
* Average: 12069.77 MiB/s, 377.18 obj/s

Throughput, split into 23 x 1s:
 * Fastest: 12.75GiB/s, 408.08 obj/s
 * 50% Median: 12.12GiB/s, 387.96 obj/s
 * Slowest: 9863.2MiB/s, 308.22 obj/s

----------------------------------------
Operation: GET. Concurrency: 256
* Average: 26768.82 MiB/s, 836.53 obj/s

Throughput, split into 298 x 1s:
 * Fastest: 26.72GiB/s, 854.93 obj/s
 * 50% Median: 26.19GiB/s, 838.18 obj/s
 * Slowest: 20.70GiB/s, 662.39 obj/s
warp: Requesting stage cleanup start...
warp: Client 192.168.93.102:7761: Requested stage cleanup start...
warp: Client 192.168.13.217:7761: Requested stage cleanup start...
warp: Client 192.168.177.0:7761: Requested stage cleanup start...
warp: Client 192.168.239.254:7761: Requested stage cleanup start...
warp: Client 192.168.93.102:7761: Finished stage cleanup...
warp: Client 192.168.13.217:7761: Finished stage cleanup...
warp: Client 192.168.239.254:7761: Finished stage cleanup...
warp: Client 192.168.177.0:7761: Finished stage cleanup...
warp: Cleanup done.

```