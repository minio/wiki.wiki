This document talks about setting up a local MinIO in k8s with Dremio. It uses self signed certs with MinIO and skip cert verification for testing the integration.

Follow the below steps

Step-1: Create a kind cluster with configuration

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
  - role: worker
  - role: worker
```

```sh
kind create cluster --config kind-config.yml
```

Step-2: Deploy the latest MinIO operator

```sh
kubectl minio init
```

Step-3: Create a MinIO tenant

```sh
kubectl create ns tenant-ns
kubectl minio tenant create tenant-1 --servers 4 --volumes 4 --capacity 4Gi --namespace tenant-ns
```

Step-4: Get MinIO tenant credentials and take a note of these values

```sh
kubectl get secrets/tenant-1-user-1 -n tenant-ns -oyaml | yq '.data."CONSOLE_ACCESS_KEY"' | base64 -d
kubectl get secrets/tenant-1-user-1 -n tenant-ns -oyaml | yq '.data."CONSOLE_SECRET_KEY"' | base64 -d
```

Step-5: Port froward to the `minio` service of tenant

```sh
kubectl port-forward svc/minio -n tenant-ns 9443:443
```

Step-6: Create an alias for the tenant and create a sample bucket for testing with Dremio

```sh
mc alias set myminio https://localhost:9443/ WZaBqLMGYViJ0Sba XMPAlfUUM4rnaAnGTxPKzeYYcBiRlUVr --insecure
mc mb myminio/openlake --insecure
```

Step-7: Clone `openlake` and `dremio` github repos

```sh
git clone https://github.com/minio/openlake
git clone https://github.com/dremio/dremio-cloud-tools
```

Step-8: Copy the same MinIO helm values YAML and update as below

```sh
cp ~/openlake/dremio/charts/values.minio.yaml ~/dremio-cloud-tools/charts/dremio_v2/ 
```

```yaml
distStorage:
  type: "aws"

  aws:
    bucketName: "openlake"
    path: "/dremio"
    authentication: "accessKeySecret"
    credentials:
     accessKey: "9RW081BM1STLAWQHXS07"
     secret: "L2GCeGRpHUbaQwrCEcW7tnmExuhmUkYN4c2ly49E"

    extraProperties: |
     <property>
       <name>fs.s3a.endpoint</name>
       <value>minio.tenant-ns.svc.cluster.local</value>
     </property>
     <property>
       <name>fs.s3a.path.style.access</name>
       <value>true</value>
     </property>
     <property>
       <name>dremio.s3.compat</name>
       <value>true</value>
     </property>
```

Step-9: Update dremio helm templates to disable cert checking

* dremio_v2/templates/dremio-coordinator.yaml

```yaml
        - name: DREMIO_JAVA_SERVER_EXTRA_OPTS
          value: >-
            {{- include "dremio.coordinator.extraStartParams" $ | nindent 12 -}}
            -Dzookeeper=zk-hs:2181
            -Dservices.coordinator.enabled=true
            -Dservices.coordinator.master.enabled=false
            -Dservices.coordinator.master.embedded-zookeeper.enabled=false
            -Dservices.executor.enabled=false
            -Dservices.conduit.port=45679
            -Dcom.amazonaws.sdk.disableCertChecking=true
```

* dremio_v2/templates/dremio-executor.yaml

```yaml
        - name: DREMIO_JAVA_SERVER_EXTRA_OPTS
          value: >-
            {{- include "dremio.executor.extraStartParams" (list $ $engineName) | nindent 12 -}}
            -Dzookeeper=zk-hs:2181
            -Dservices.coordinator.enabled=false
            -Dservices.coordinator.master.enabled=false
            -Dservices.coordinator.master.embedded-zookeeper.enabled=false
            -Dservices.executor.enabled=true
            -Dservices.conduit.port=45679
            -Dservices.node-tag={{ $engineName }}
            -Dcom.amazonaws.sdk.disableCertChecking=true
```

* dremio_v2/templates/dremio-master.yaml

```yaml
        - name: DREMIO_JAVA_SERVER_EXTRA_OPTS
          value: >-
            {{- include "dremio.coordinator.extraStartParams" $ | nindent 12 -}}
            -Dzookeeper=zk-hs:2181
            -Dservices.coordinator.enabled=true
            -Dservices.coordinator.master.enabled=true
            -Dservices.coordinator.master.embedded-zookeeper.enabled=false
            -Dservices.executor.enabled=false
            -Dservices.conduit.port=45679
            -Dcom.amazonaws.sdk.disableCertChecking=true
```

Step-10: Install Dremio using helm charts

```sh
helm install dremio dremio_v2 -f dremio_v2/values.minio.yaml --namespace dremio --create-namespace
```
Note: You may need to wait for few mins to make sure all Dremio pods come running

Step-11: Verify new prefixes created under out test bucket

```sh
mc ls myminio/openlake/dremio/uploads --insecure
```

Step-12: Port forward to `dremio-client` to access Dremio console at http://localhost:9047

```sh
kubectl port-forward svc/dremio-client -n dremio 9047
```

Step-13: Access the Dremio portal, create a user and load sample file and run a query to verify as per below screen shots

![image](https://github.com/minio/wiki/assets/6771252/13b30c8c-d05a-415a-97c5-6310b324ecbc)

![image](https://github.com/minio/wiki/assets/6771252/6eee73cc-6185-4004-bfd2-7b5a1ddd2547)

![image](https://github.com/minio/wiki/assets/6771252/f5b40129-e83e-4a0c-b395-d26a1933ad60)

![image](https://github.com/minio/wiki/assets/6771252/7f9719c6-8784-448e-8370-ea75ae79c0df)

Step-14: Verify the sample SCV file uploaded to the bucket

```sh
mc ls --summarize --recursive myminio/openlake/dremio/uploads --insecure
```