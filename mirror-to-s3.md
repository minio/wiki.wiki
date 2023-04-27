### Objective:

To show how mirror can work with s3

### Steps:

1. Create the alias for both, MinIO and S3:

```sh
$ mc alias set myminio http://192.168.0.13:9000 minio minio123
Added `myminio` successfully.

$ mc alias set myminio-s3 https://s3.amazonaws.com ACCESSKEY SECRETKEY
Added `myminio-s3` successfully.
```

2. Mirror data from MinIO to s3:

```sh
$ mc mirror --watch myminio/jhdkajshdajkshdajkshdkajshd myminio-s3/jhdkajshdajkshdajkshdkajshd
```

3. Observe data is being mirrored:

![image](https://user-images.githubusercontent.com/6667358/234984521-e9e2488a-e9da-4450-9d6e-3d16a900721c.png)
