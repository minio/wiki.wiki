### Inspired from:

* https://codingbee.net/tutorials/kubernetes/services-nodeport

### Other relevant links:

* https://kind.sigs.k8s.io/docs/user/configuration/#api-server
* https://github.com/kubernetes-sigs/kind/issues/1875
* https://stackoverflow.com/questions/63850398/exposing-a-kubernetes-pod-via-service-in-kind-kubernetes-cluster
* https://porter.sh/best-practices/kind/#:~:text=By%20default%2C%20KinD%20sets%20up,0.1%20).
* https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0

### Steps:

1. Delete any previous cluster if any

```sh
kind delete cluster
```

2. Create the configuration file for `kind`:

* File name: `kind-config-node-port.yaml`

* Content:

```yaml
# I got this config from:
# https://github.com/kubernetes-sigs/kind/issues/1875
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
  - containerPort: 30081
    hostPort: 30081
    listenAddress: "127.0.0.1"
    protocol: TCP    

```

```console
$ kind create cluster --config=kind-config-node-port.yaml 
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.24.0) 🖼 
 ✓ Preparing nodes 📦  
 ✓ Writing configuration 📜 
 ✓ Starting control-plane 🕹️ 
 ✓ Installing CNI 🔌 
 ✓ Installing StorageClass 💾 
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Thanks for using kind! 😊
```

3. Install the operator:

```sh
kubectl apply -k github.com/minio/operator/
```
If you need a specific version use 
```
kubectl apply -k [github.com/minio/operator/resources/](http://github.com/minio/operator/resources/)\?ref\=v5.0.7
```
4. Install the tenant:

```sh
kubectl apply -k ~/operator/examples/kustomization/tenant-lite
```
NOTE: you might need to customize build the yaml

5. Since we have one node only, remove one replica from operator so we have only one:

<img width="1840" alt="image" src="https://user-images.githubusercontent.com/6667358/190838741-20dd37f4-da60-4509-83ad-54db1a996c96.png">

6. Wait for Tenant to be ready:

<img width="1840" alt="Screen Shot 2022-09-16 at 11 24 52 PM" src="https://user-images.githubusercontent.com/6667358/190838764-02d7d1e9-fb81-452e-9740-1b6191d9df66.png">

7. Then, change the service to become `NodePort`:

<img width="1840" alt="image" src="https://user-images.githubusercontent.com/6667358/190838807-57f5b1a8-fa78-47ab-9915-11f1acedd4e7.png">

8. Match the port of the service with the port available in your host:

<img width="1720" alt="image" src="https://user-images.githubusercontent.com/6667358/190838876-68738196-ea01-4427-a240-dd13e452b7f6.png">

9. Then you can access the UI via `https://localhost:30080/login`:

<img width="1840" alt="Screen Shot 2022-09-16 at 11 29 47 PM" src="https://user-images.githubusercontent.com/6667358/190838896-4e34235e-df83-4305-8159-4f0faa43b3ee.png">
