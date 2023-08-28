Prerequisites
Before you start, ensure you have the following prerequisites in place:

- Helm installed and configured on your local system.
- kubectl configured to connect to your Kubernetes cluster.

## Deploy minio

### 1. Create a Kind Cluster:
Create a Kubernetes cluster using Kind. Use the kind-config.yml file for your desired cluster configuration.
```sh
kind create cluster --config kind-config.yaml
```

### 2. Deploy MinIO Operator:
```sh
kubectl minio init
```
### 3. Create a MinIO Tenant:

- Create a new namespace for the MinIO tenant:
```sh
kubectl create ns tenant-ns
```
- Deploy a MinIO tenant with the specified resources and capacity:
```sh
kubectl minio tenant create tenant-1 --servers 4 --volumes 4 --capacity 4Gi --namespace tenant-ns
```
### 4. Get MinIO Tenant Credentials:
```sh
export CONSOLE_ACCESS_KEY=$(kubectl get secrets/tenant-1-user-1 -n tenant-ns -oyaml | yq '.data."CONSOLE_ACCESS_KEY"' | base64 -d)
export CONSOLE_SECRET_KEY=$(kubectl get secrets/tenant-1-user-1 -n tenant-ns -oyaml | yq '.data."CONSOLE_SECRET_KEY"' | base64 -d)
```
### 5. Port Forward to MinIO Service:
```sh
kubectl port-forward svc/minio -n tenant-ns 9443:443
```
### 6. Create an Alias and Sample Bucket:
```
mc alias set myminio https://localhost:9443/ $CONSOLE_ACCESS_KEY $CONSOLE_SECRET_KEY --insecure
mc mb myminio/openlake --insecure
```

## Deploy Trino using Helm

### 1. Add Trino Helm Repository:
```sh
helm repo add trino https://trinodb.github.io/charts
```
### 2. Create a configuration file with minio details

```
## example.yaml


image:
  tag: "424"
server:
  workers: 3
coordinator:
  jvm:
    maxHeapSize: "8G"
worker:
  jvm:
    maxHeapSize: "8G"

configProperties: |-
  coordinator=true
  node-scheduler.include-coordinator=false
  http-server.http.port=8080
  query.max-memory=5GB
  query.max-memory-per-node=1GB

  hive.metastore=file
  hive.s3-file-system-type=TRINO
  hive.metastore.catalog.dir=s3://datalake/
  hive.s3.aws-access-key=18ON6V75D8HQGJIHADVL
  hive.s3.aws-secret-key=xdDlV1PTVBXgQQfc39seq1g3rlwKcSAa7tKZoom7
  hive.s3.endpoint=minio.tenant-ns.svc.cluster.local
  hive.s3.path-style-access=true
  hive.s3select-pushdown.enabled=true
  hive.s3.ssl.enabled=false

  # Other properties for your configuration
```
Replace $CONSOLE_ACCESS_KEY and $CONSOLE_SECRET_KEY with the actual values or the references you have.

### 3. Deploy Trino using Helm by specifying this file.
```sh
helm install -f example.yaml example-trino-cluster trino/trino
```

## Executing queries

### 1. Store the coordinator pod name in a shell variable called POD_NAME.
```
POD_NAME=$(kubectl get pods -l "app=trino,release=example-trino-cluster,component=coordinator" -o name)
```

### 2. Create the tunnel from the coordinator pod to the client.
```
kubectl port-forward $POD_NAME 8080:8080
```
### 3. Download and access trino cli
Make sure to have a jaava runtime installed before downloading

```sh
wget https://repo1.maven.org/maven2/io/trino/trino-cli/424/trino-cli-424-executable.jar -O trino
```
```sh
chmod +x ./trino
```
```sh
 ./trino --server http://localhost:8080
```
Run queries