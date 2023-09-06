### Objective:

To add environment variables via Tenant Helm Chart

### Pre-Steps:

* Download Tenant from: https://github.com/minio/operator/blob/master/helm-releases/tenant-5.0.7.tgz
* Uncompress Downloaded File from `tenant-5.0.7.tgz` to just `tenant`
* `tenant` should be just the folder
* Locate `env` section in the values:
```yaml
## MinIO Tenant Definition
tenant:
  ## Add environment variables to be set in MinIO container (https://github.com/minio/minio/tree/master/docs/config)
  env: [ ]
```
* Change `env` to:
```yaml
## MinIO Tenant Definition
tenant:
  env:
  - name: MINIO_BROWSER_LOGIN_ANIMATION
    value: "false"
```

### Steps:

1. Have a cluster ready

2. Have Operator already installed

3. Deploy Tenant with Helm Chart from pre-steps:

```sh
cd ~/Downloads # Position yourself where the tenant folder with modified values is located

### Then deploy the tenant
helm install \
  --namespace tenant-ns \
  --create-namespace \
  tenant-ns ./tenant
```

> You should see:

```sh
$ helm install \
>   --namespace tenant-ns \
>   --create-namespace \
>   tenant-ns ./tenant
NAME: tenant-ns
LAST DEPLOYED: Wed Sep  6 05:15:30 2023
NAMESPACE: tenant-ns
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
To connect to the myminio tenant if it doesn't have a service exposed, you can port-forward to it by running:

  kubectl --namespace tenant-ns port-forward svc/myminio-console 9443:9443

  Then visit the MinIO Console at https://127.0.0.1:9443
```

> Wait for couple of minutes and in the Operator UI, you should see:

![Screenshot 2023-09-06 at 5 17 08 AM](https://github.com/cniackz/public/assets/6667358/339155ce-00b2-4e92-8a96-1ca2847eb15b)

> All pods should be running:

![Screenshot 2023-09-06 at 5 17 39 AM](https://github.com/cniackz/public/assets/6667358/3ced5be1-095f-48d0-985c-3e288d2106a7)

4. Make sure the env var was deployed:

> Where MINIO_BROWSER_LOGIN_ANIMATION should be false:

![Screenshot 2023-09-06 at 5 19 08 AM](https://github.com/cniackz/public/assets/6667358/d8b80c22-79c1-4728-bd7a-a2255ed671b6)

5. Then read at https://github.com/minio/minio/pull/17123

6. Expose the service and verify that this actually works

* If `MINIO_BROWSER_LOGIN_ANIMATION` is `on`, I can see the animation moving
* If `MINIO_BROWSER_LOGIN_ANIMATION` is `false` or `off`, I can see the animation static
* Also this should helps with the port-forward as far as I read it, good!.




