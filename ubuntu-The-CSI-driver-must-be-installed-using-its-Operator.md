### Steps:

1. Created healthy OpenShift Cluster in my Ubuntu Machine:

```sh
kind delete cluster
```
```sh
crc stop
```
```sh
crc delete -f
```
```sh
crc cleanup
```
```sh
crc config set cpus 4
```
```sh
crc config set memory 9216
```
```sh
crc setup
```
```sh
crc start -c 4 -m 9216
```
```sh
oc login -u kubeadmin https://api.crc.testing:6443
```

> I expect you to see:

```sh
INFO 3 operators are progressing: image-registry, network, service-ca 
INFO 2 operators are progressing: image-registry, network 
INFO Operator network is progressing              
INFO All operators are available. Ensuring stability... 
INFO Operators are stable (2/3)...                
INFO Operators are stable (3/3)...                
INFO Adding crc-admin and crc-developer contexts to kubeconfig... 
Started the OpenShift cluster.

The server is accessible via web console at:
  https://console-openshift-console.apps-crc.testing

Log in as administrator:
  Username: kubeadmin
  Password: 57c6K-5wbnG-a4V6h-fVVYF

Log in as user:
  Username: developer
  Password: developer

Use the 'oc' command line interface:
  $ eval $(crc oc-env)
  $ oc login -u developer https://api.crc.testing:6443
```

2. Attached as disk to the crc vm:

```sh
cd /var/lib/libvirt/images;
virsh attach-disk crc /var/lib/libvirt/images/ubuntu-box1-vm-disk1-5G vdb --cache none;
cd ~
```

> Result:

```sh
ccelis@asus:~$ cd /var/lib/libvirt/images;
ccelis@asus:/var/lib/libvirt/images$ virsh attach-disk crc /var/lib/libvirt/images/ubuntu-box1-vm-disk1-5G vdb --cache none;
Disk attached successfully

ccelis@asus:/var/lib/libvirt/images$ cd ~
ccelis@asus:~$ 
```

3. Installed DirectPV Helm Operator with OLM:

* Push images:

```sh
cd ~
rm -rf ~/directpv/
git clone git@github.com:minio/directpv.git
cd ~/directpv/operator
docker buildx build --platform linux/amd64 -t quay.io/cniackz4/directpv-operator:4.0.8 . --push
operator-sdk generate kustomize manifests -q --package minio-directpv-operator
(cd config/manager && kustomize edit set image controller=quay.io/cniackz4/directpv-operator:4.0.8)
kustomize build config/manifests | operator-sdk generate bundle -q --version 4.0.8 --package minio-directpv-operator --use-image-digests
operator-sdk bundle validate ./bundle
docker build -f bundle.Dockerfile -t quay.io/cniackz4/directpv-operator-bundle:v4.0.8 . --push
```

* Deploy the Operator:

```sh
oc login -u kubeadmin https://api.crc.testing:6443
operator-sdk run bundle quay.io/cniackz4/directpv-operator-bundle:v4.0.8
```

> Result:

```sh
ccelis@asus:~$ oc login -u kubeadmin https://api.crc.testing:6443
Logged into "https://api.crc.testing:6443" as "kubeadmin" using existing credentials.

You have access to 65 projects, the list has been suppressed. You can list all projects with 'oc projects'

Using project "default".
ccelis@asus:~$ operator-sdk run bundle quay.io/cniackz4/directpv-operator-bundle:v4.0.8
INFO[0009] Creating a File-Based Catalog of the bundle "quay.io/cniackz4/directpv-operator-bundle:v4.0.8" 
INFO[0009] Generated a valid File-Based Catalog         
INFO[0017] Created registry pod: quay-io-cniackz4-directpv-operator-bundle-v4-0-8 
INFO[0017] Created CatalogSource: minio-directpv-operator-catalog 
INFO[0017] OperatorGroup "operator-sdk-og" created      
INFO[0017] Created Subscription: minio-directpv-operator-v4-0-8-sub 
INFO[0025] Approved InstallPlan install-7pc24 for the Subscription: minio-directpv-operator-v4-0-8-sub 
INFO[0025] Waiting for ClusterServiceVersion "default/minio-directpv-operator.v4.0.8" to reach 'Succeeded' phase 
INFO[0025]   Waiting for ClusterServiceVersion "default/minio-directpv-operator.v4.0.8" to appear 
INFO[0042]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.8" phase: Pending 
INFO[0044]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.8" phase: Installing 
INFO[0065]   Found ClusterServiceVersion "default/minio-directpv-operator.v4.0.8" phase: Succeeded 
INFO[0065] OLM has successfully installed "minio-directpv-operator.v4.0.8" 

```

* To verify, look at default namespace in a pod where manager container is located, there should be no restarts:

<img width="1796" alt="Screenshot 2023-10-03 at 8 00 27 PM" src="https://github.com/cniackz/public/assets/6667358/420345b4-d790-4bdc-8500-1e042254ddc4">

4. Deploy DirectPV by using CRD of Operator.

> File: `https://github.com/minio/directpv/blob/master/operator/examples/my-directpv.yaml`

```yaml
apiVersion: charts.quay.io/v1alpha1
kind: DirectPVChart
metadata:
  name: directpvchart-sample
spec:
  # Default values copied from <project_dir>/helm-charts/directpv-chart/values.yaml
  affinity: {}
  fullnameOverride: ""
  image:
    pullPolicy: IfNotPresent
  imagePullSecrets: []
  nameOverride: ""
  nodeSelector: {}
  podAnnotations: {}
  podSecurityContext: {}
  replicaCount: 1
  resources: {}
  securityContext: {}
  serviceAccount:
    annotations: {}
    create: true
    name: ""
  tolerations: []

```

```sh
oc apply -f my-directpv.yaml
```

> Result:

```sh
ccelis@asus:~$ oc apply -f my-directpv.yaml
directpvchart.charts.quay.io/directpvchart-sample created
```

5. Give permissions:

```sh
ccelis@asus:~$ oc get serviceaccount -n directpv
NAME              SECRETS   AGE
builder           1         115s
default           1         115s
deployer          1         115s
directpv-min-io   1         115s
```

> Service Accounts with permissions:

```sh
oc adm policy add-scc-to-user privileged -n directpv -z builder
oc adm policy add-scc-to-user privileged -n directpv -z default
oc adm policy add-scc-to-user privileged -n directpv -z deployer
oc adm policy add-scc-to-user privileged -n directpv -z directpv-min-io
```

6. Discover:

```sh
ccelis@asus:~$ kubectl directpv discover

 Discovered node 'crc-lz7xw-master-0' ✔

┌─────────────────────┬────────────────────┬───────┬─────────┬────────────┬──────┬───────────┬─────────────┐
│ ID                  │ NODE               │ DRIVE │ SIZE    │ FILESYSTEM │ MAKE │ AVAILABLE │ DESCRIPTION │
├─────────────────────┼────────────────────┼───────┼─────────┼────────────┼──────┼───────────┼─────────────┤
│ 252:16$L7RxKRf0k... │ crc-lz7xw-master-0 │ vdb   │ 5.0 GiB │ xfs        │ -    │ YES       │ -           │
└─────────────────────┴────────────────────┴───────┴─────────┴────────────┴──────┴───────────┴─────────────┘

Generated 'drives.yaml' successfully.
```

7. Init:

```sh
ccelis@asus:~$ kubectl directpv init drives.yaml --dangerous

 ███████████████████████████████████████████████████████████████████████████ 100%

 Processed initialization request '4d5a76da-0d39-49b4-b756-a75a240c07d2' for node 'crc-lz7xw-master-0' ✔

┌──────────────────────────────────────┬────────────────────┬───────┬─────────┐
│ REQUEST_ID                           │ NODE               │ DRIVE │ MESSAGE │
├──────────────────────────────────────┼────────────────────┼───────┼─────────┤
│ 4d5a76da-0d39-49b4-b756-a75a240c07d2 │ crc-lz7xw-master-0 │ vdb   │ Success │
└──────────────────────────────────────┴────────────────────┴───────┴─────────┘
ccelis@asus:~$ 

```

8. Info:

```sh
ccelis@asus:~$ kubectl directpv info
┌──────────────────────┬──────────┬───────────┬─────────┬────────┐
│ NODE                 │ CAPACITY │ ALLOCATED │ VOLUMES │ DRIVES │
├──────────────────────┼──────────┼───────────┼─────────┼────────┤
│ • crc-lz7xw-master-0 │ 5.0 GiB  │ 0 B       │ 0       │ 1      │
└──────────────────────┴──────────┴───────────┴─────────┴────────┘

0 B/5.0 GiB used, 0 volumes, 1 drives

```

9. Test to get a PV from DirectPV:

```sh
helm repo add minio https://charts.min.io/
```

```sh
oc login -u kubeadmin https://api.crc.testing:6443
k create namespace minio
```

```sh
helm install \
  --namespace minio \
  --set rootUser=rootuser,rootPassword=rootpass123 \
  --set replicas=1 \
  --set persistence.storageClass=directpv-min-io \
  --set persistence.size=64Mi \
  --set resources.requests.memory=64Mi \
  --generate-name minio/minio
```

```sh
ccelis@asus:~$ oc get serviceaccount -n minio
NAME       SECRETS   AGE
builder    1         69s
default    1         69s
deployer   1         69s
minio-sa   1         27s
```

```sh
oc adm policy add-scc-to-user privileged -n minio -z builder
oc adm policy add-scc-to-user privileged -n minio -z default
oc adm policy add-scc-to-user privileged -n minio -z deployer
oc adm policy add-scc-to-user privileged -n minio -z minio-sa
```

```sh
$ k directpv info
┌──────────────────────┬──────────┬───────────┬─────────┬────────┐
│ NODE                 │ CAPACITY │ ALLOCATED │ VOLUMES │ DRIVES │
├──────────────────────┼──────────┼───────────┼─────────┼────────┤
│ • crc-lz7xw-master-0 │ 5.0 GiB  │ 64 MiB    │ 1       │ 1      │
└──────────────────────┴──────────┴───────────┴─────────┴────────┘

64 MiB/5.0 GiB used, 1 volumes, 1 drives
```

```sh
$ oc get pv 
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                                                 STORAGECLASS                   REASON   AGE
pvc-0f0d955b-5169-4a49-9f25-6dac17a172c0   64Mi       RWO            Delete           Bound    minio/export-minio-1696440903-0                       directpv-min-io                         3m59s
pvc-50f94d13-df5e-40ee-a809-d9311d901fbb   30Gi       RWX            Delete           Bound    openshift-image-registry/crc-image-registry-storage   crc-csi-hostpath-provisioner            15d

```

### To run CSI Tests:

1. Create the access file:

```yaml
oc config view --raw > kubeconfig.yaml
```

2. Get these files:

* [manifest.yaml](https://github.com/Praveenrajmani/redhat-certification/blob/main/manifest.yaml)
* [storageclass.yaml](https://github.com/Praveenrajmani/redhat-certification/blob/main/storageclass.yaml)

3. Run test from [run tests](https://redhat-connect.gitbook.io/openshift-badges/badges/container-storage-interface-csi-1/workflow/running-the-csi-tests)

* Login: https://access.redhat.com/RegistryAuthentication

```sh
podman login registry.redhat.io
```

```sh
podman run -v `pwd`:/data:z --rm -it registry.redhat.io/openshift4/ose-tests sh -c "KUBECONFIG=/home/ccelis/directpv/operator/examples/kubeconfig.yaml TEST_CSI_DRIVER_FILES=/home/ccelis/directpv/operator/examples/manifest.yaml /usr/bin/openshift-tests run openshift/csi --junit-dir /home/ccelis/directpv/operator/examples/results"
```

```sh
podman run -v /home/ccelis/directpv/operator/examples:/data -v `pwd`:/data:z --rm -it registry.redhat.io/openshift4/ose-tests sh -c "KUBECONFIG=/data/kubeconfig.yaml TEST_CSI_DRIVER_FILES=/data/manifest.yaml /usr/bin/openshift-tests run openshift/csi --junit-dir /data/results"
```

```sh
cd /home/ccelis/directpv/operator/examples
podman run -v `pwd`:/data:z --rm -it registry.redhat.io/openshift4/ose-tests sh -c "KUBECONFIG=/data/kubeconfig.yaml TEST_CSI_DRIVER_FILES=/data/manifest.yaml /usr/bin/openshift-tests run openshift/csi --junit-dir /data/results"
```