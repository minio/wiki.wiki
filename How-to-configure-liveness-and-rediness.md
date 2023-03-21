### Objective:

To be able to talk to `/minio/health/live` and see if MinIO Server is alive.

### User Story:

This is specially useful when a node goes down and MinIO Server is death. If Pod is death we want to know that so that the other servers can work without it.

* `if there is no liveness configured then it won't work so bringing down a pod would still route the request to downed pod`

### Tenant Specification:

```yaml
spec:
  liveness:
    initialDelaySeconds: 60
    periodSeconds: 20
    tcpSocket:
      port: 9000
  readiness:
    tcpSocket:
      port: 9000
    initialDelaySeconds: 60
    periodSeconds: 20
```

### Verification:

* the cordoned pod must not have an entry
* liveness failed pod must not have an entry

```sh
$ kubectl get endpoints myminio-hl -n tenant-lite -o json | jq -r .subsets[].addresses[].nodeName
kind-worker2
kind-worker
kind-worker4
kind-worker3
```

### Tain a node:

```sh
kubectl taint nodes kind-worker key1=value1:NoSchedule
kubectl taint nodes kind-worker key1=value1:NoSchedule-
```

### Conclusion:

* `mc` can get frozen if no readiness and liveness is added, we saw that already in OpenShift and can be reproduced in kind/k8s
* I think Readiness does the trick:

```
# // Readiness Probe for container readiness. Container will be removed from service endpoints if the probe fails.
```