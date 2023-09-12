1. Env Vars:

`MINIO_CONSOLE_TLS_ENABLE` as `on`
`MINIO_OPERATOR_RUNTIME`   as `OpenShift`

```yaml
          env:
            - name: MINIO_CONSOLE_TLS_ENABLE
              value: 'on'
            - name: OPERATOR_STS_ENABLED
              value: 'off'
            - name: MINIO_OPERATOR_RUNTIME
              value: OpenShift
```

2. 3 Volumes:

* `sts-tls`
* `openshift-service-ca`
* `openshift-csr-signer-ca`

```yaml
      volumes:
        - name: sts-tls
          projected:
            sources:
              - secret:
                  name: sts-tls
                  items:
                    - key: tls.crt
                      path: public.crt
                    - key: tls.key
                      path: private.key
                  optional: true
            defaultMode: 420
        - name: openshift-service-ca
          configMap:
            name: openshift-service-ca.crt
            items:
              - key: service-ca.crt
                path: service-ca.crt
            defaultMode: 420
            optional: true
        - name: openshift-csr-signer-ca
          projected:
            sources:
              - secret:
                  name: openshift-csr-signer-ca
                  items:
                    - key: tls.crt
                      path: tls.crt
                  optional: true
            defaultMode: 420
```
```yaml
          imagePullPolicy: IfNotPresent
          volumeMounts:
            - name: openshift-service-ca
              mountPath: /tmp/service-ca
            - name: openshift-csr-signer-ca
              mountPath: /tmp/csr-signer-ca
            - name: sts-tls
              mountPath: /tmp/sts
```