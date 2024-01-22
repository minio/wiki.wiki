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