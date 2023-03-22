### Objective:

To document how to use DirectPV without MinIO

### Steps:

1. Create a claim:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: please-remove-me-cesar
  namespace: ns-3
  annotations:
    volume.beta.kubernetes.io/storage-provisioner: direct-csi-min-io
    volume.kubernetes.io/selected-node: minio-k8s18
  finalizers:
    - kubernetes.io/pvc-protection
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: directpv-min-io
  volumeMode: Filesystem
```

2. Apply the claim:

```sh
kubectl apply -f /Users/cniackz/minio/claim.yaml
```

3. Look how DirectPV bound it:

<img width="1840" alt="Screenshot 2023-03-22 at 9 59 02 AM" src="https://user-images.githubusercontent.com/6667358/226927577-54bc2c97-4f3a-4cf7-a615-830b2b31d7a9.png">

### Notes:

* You have to specify the node: `volume.kubernetes.io/selected-node: minio-k8s18` otherwise will be pending state.
