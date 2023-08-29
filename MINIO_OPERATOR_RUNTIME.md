We do append the cert in OpenShift when using OperatorHub:

* 5.0.7 version
* Tue Aug 29 2023 at 11:21 am
* MINIO_OPERATOR_RUNTIME in minio-operator deployment:

```yaml
          env:
            - name: MINIO_OPERATOR_RUNTIME
              value: OpenShift
            - name: MINIO_CONSOLE_TLS_ENABLE
              value: 'off'
            - name: OPERATOR_STS_ENABLED
              value: 'off'
            - name: OPERATOR_CONDITION_NAME
              value: minio-operator-rhmp.v5.0.7
```

<img width="1796" alt="Screenshot 2023-08-29 at 11 20 47 AM" src="https://github.com/cniackz/public/assets/6667358/a137b4ae-856c-4505-a793-9d6daff241dd">
