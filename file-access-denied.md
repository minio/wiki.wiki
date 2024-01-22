### Signature:

```
API: SYSTEM()
Time: 19:55:22 UTC 01/22/2024
Error: Drive https://celis-pool-0-2.celis-hl.celis.svc.cluster.local:9000/export1, path (.minio.sys/pool.bin) returned an error (file access denied) (*fmt.wrapError)
      13: internal/logger/logonce.go:118:logger.(*logOnceType).logOnceIf()
      12: internal/logger/logonce.go:149:logger.LogOnceIf()
      11: cmd/erasure-object.go:560:cmd.readAllXL()
      10: cmd/erasure-object.go:628:cmd.erasureObjects.getObjectFileInfo()
       9: cmd/erasure-object.go:227:cmd.erasureObjects.GetObjectNInfo()
       8: cmd/erasure-sets.go:761:cmd.(*erasureSets).GetObjectNInfo()
       7: cmd/config-common.go:38:cmd.readConfigWithMetadata()
       6: cmd/config-common.go:59:cmd.readConfig()
       5: cmd/erasure-server-pool-decom.go:384:cmd.(*poolMeta).load()
       4: cmd/erasure-server-pool-decom.go:497:cmd.(*erasureServerPools).Init()
       3: cmd/erasure-server-pool.go:146:cmd.newErasureServerPools()
       2: cmd/server-main.go:785:cmd.newObjectLayer()
       1: cmd/server-main.go:611:cmd.serverMain()
ERROR Unable to initialize backend: Prefix access is denied: .minio.sys/pool.bin
```

### MinIO Version:

* quay.io/minio/minio@sha256:ac727c1d3d54dda5dddb687f7304ece600237792e01a73d134e129e3c5c26dae

### Solution:

Created 3 debug pods with root access to change the ownership as needed:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod-0
  namespace: celis
spec:
  nodeSelector:
    node: "25"
  securityContext:
    runAsGroup: 0
    runAsNonRoot: false
    runAsUser: 0
  containers:
  - name: debug-container
    image: busybox
    command: ["/bin/sh"]
    stdin: true
    tty: true
    volumeMounts:
    - name: data-volume-0
      mountPath: /export0
    - name: data-volume-1
      mountPath: /export1
  volumes:
  - name: data-volume-0
    persistentVolumeClaim:
      claimName: data0-celis-pool-0-0
  - name: data-volume-1
    persistentVolumeClaim:
      claimName: data1-celis-pool-0-0

```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod-1
  namespace: celis
spec:
  nodeSelector:
    node: "26"
  securityContext:
    runAsGroup: 0
    runAsNonRoot: false
    runAsUser: 0
  containers:
  - name: debug-container
    image: busybox
    command: ["/bin/sh"]
    stdin: true
    tty: true
    volumeMounts:
    - name: data-volume-2
      mountPath: /export2
    - name: data-volume-3
      mountPath: /export3
  volumes:
  - name: data-volume-2
    persistentVolumeClaim:
      claimName: data0-celis-pool-0-1
  - name: data-volume-3
    persistentVolumeClaim:
      claimName: data1-celis-pool-0-1

```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-pod-2
  namespace: celis
spec:
  nodeSelector:
    node: "27"
  securityContext:
    runAsGroup: 0
    runAsNonRoot: false
    runAsUser: 0
  containers:
  - name: debug-container
    image: busybox
    command: ["/bin/sh"]
    stdin: true
    tty: true
    volumeMounts:
    - name: data-volume-4
      mountPath: /export4
    - name: data-volume-5
      mountPath: /export5
  volumes:
  - name: data-volume-4
    persistentVolumeClaim:
      claimName: data0-celis-pool-0-2
  - name: data-volume-5
    persistentVolumeClaim:
      claimName: data1-celis-pool-0-2
```

Then applied the proper permissions:

```shell
# Pod 1:
chown -R 1000730000 /export0/.minio.sys/
chown -R 1000730000 /export1/.minio.sys/

# Pod 2:
chown -R 1000730000 /export2/.minio.sys/
chown -R 1000730000 /export3/.minio.sys/

# Pod 3:
chown -R 1000730000 /export4/.minio.sys/
chown -R 1000730000 /export5/.minio.sys/
```
