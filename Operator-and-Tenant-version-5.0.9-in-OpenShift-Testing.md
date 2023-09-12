### Objective:

Test Operator and Tenant v5.0.9 in OpenShift

### Files:

* [Operator](https://github.com/cniackz/bash-config/blob/main/config-files/kustomize/Operator/openshift/openshift-operator-5-0-9.yaml)

* [Tenant](https://github.com/cniackz/bash-config/blob/main/config-files/kustomize/Tenant/openshift/openshift-tenant-5-0-9.yaml)

### Commands:

```
oc apply -f operator.yaml
oc apply -f tenant.yaml
```

### Routes:

<img width="1840" alt="Screenshot 2023-09-12 at 3 30 55 PM" src="https://github.com/cniackz/public/assets/6667358/54275b8e-fc38-41bf-b455-61089ed06859">

<img width="1840" alt="Screenshot 2023-09-12 at 3 31 02 PM" src="https://github.com/cniackz/public/assets/6667358/ffe2f0a3-6cee-4e7e-918b-4089d48a9fc4">
