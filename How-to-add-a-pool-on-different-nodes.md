### Objective:

To add a pool on different nodes.

### Links:

* https://github.com/cniackz/public/wiki/How-to-add-a-pool-on-different-nodes
* https://github.com/minio/wiki/wiki/How-to-add-a-pool-on-different-nodes

### Key:

* The key is to use `nodeSelector`

### Diagram:

<img width="808" alt="Screenshot 2023-03-29 at 8 14 13 AM" src="https://user-images.githubusercontent.com/6667358/228531995-6c119a0f-2107-45a0-b990-a87efc26a992.png">

### Steps:

1. Create a cluster with 8 nodes:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "127.0.0.1"
  apiServerPort: 6443
nodes:
  - role: control-plane
    extraPortMappings:
    - containerPort: 30080
      hostPort: 30080
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30081
      hostPort: 30081
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30082
      hostPort: 30082
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30083
      hostPort: 30083
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30084
      hostPort: 30084
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30085
      hostPort: 30085
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30086
      hostPort: 30086
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30087
      hostPort: 30087
      listenAddress: "127.0.0.1"
      protocol: TCP
  - role: worker
    extraPortMappings:
    - containerPort: 30088
      hostPort: 30088
      listenAddress: "127.0.0.1"
      protocol: TCP
```

2. Set Labels on Each Node, for example:

* `pool=zero` label for nodes `kind-worker`, `kind-worker2`, `kind-worker3` and `kind-worker4`
* `pool=one` label for nodes `kind-worker5`, `kind-worker6`, `kind-worker7` and `kind-worker8`

3. Install Operator:

```sh
k apply -k github.com/minio/operator/resources/\?ref\=v4.5.8
```

4. Install Tenant with One Pool over nodes with label `pool=zero` by setting `nodeSelector`:

```yaml
spec:
  certConfig: {}
  configuration:
    name: storage-configuration
  features:
    domains: {}
  image: quay.io/minio/minio:RELEASE.2023-01-12T02-06-16Z
  imagePullSecret: {}
  mountPath: /export
  podManagementPolicy: Parallel
  pools:
  - name: pool-0
    nodeSelector:
      pool: zero
```

* You can edit the Tenant Spec to add `nodeSelector`, command would be: `k edit tenant -n <tenant-namespace>`

> `pool-0` will be installed in nodes `kind-worker`, `kind-worker2`, `kind-worker3` and `kind-worker4`

5. Expand tenant by clicking in Expand button on Operator UI and select the desired expansion or just add another pool in the tenant spec, but again, `nodeSelector` field should point to `pool=one` label so that new pool added runs over `kind-worker5`, `kind-worker6`, `kind-worker7` and `kind-worker8` nodes:

<img width="1840" alt="Screenshot 2023-03-29 at 8 06 23 AM" src="https://user-images.githubusercontent.com/6667358/228530237-056f7b01-df71-4839-852e-e64da3ff9179.png">

```yaml
  - name: pool-1
    nodeSelector:
      pool: one
```

6. Then just verify the desired installation took place:

```sh
$ k get pods -n tenant-lite -o wide
NAME               READY   STATUS    RESTARTS   AGE   IP            NODE           NOMINATED NODE   READINESS GATES
myminio-pool-0-0   1/1     Running   0          12h   10.244.7.5    kind-worker    <none>           <none>
myminio-pool-0-1   1/1     Running   0          12h   10.244.5.5    kind-worker3   <none>           <none>
myminio-pool-0-2   1/1     Running   0          12h   10.244.4.10   kind-worker2   <none>           <none>
myminio-pool-0-3   1/1     Running   0          12h   10.244.8.13   kind-worker4   <none>           <none>
myminio-pool-1-0   1/1     Running   0          12h   10.244.3.10   kind-worker8   <none>           <none>
myminio-pool-1-1   1/1     Running   0          12h   10.244.6.15   kind-worker6   <none>           <none>
myminio-pool-1-2   1/1     Running   0          12h   10.244.2.7    kind-worker5   <none>           <none>
myminio-pool-1-3   1/1     Running   0          12h   10.244.1.10   kind-worker7   <none>           <none>
```

