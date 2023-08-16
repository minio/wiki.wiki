### Objective:

To deploy DirectPV in kind and document the result

### Date:

* Wed Aug 16th 2023

### Steps:

1. Create a cluster

2. Install the plugin:

```sh
$ kubectl krew install directpv
```

3. Install DirectPV in the cluster:

```sh
$ kubectl directpv install
```

> Result:

```sh
$ kubectl directpv install

 ███████████████████████████████████████████████████████████████████████████ 100%

┌──────────────────────────────────────┬──────────────────────────┐
│ NAME                                 │ KIND                     │
├──────────────────────────────────────┼──────────────────────────┤
│ directpv                             │ Namespace                │
│ directpv-min-io                      │ ServiceAccount           │
│ directpv-min-io                      │ ClusterRole              │
│ directpv-min-io                      │ ClusterRoleBinding       │
│ directpv-min-io                      │ Role                     │
│ directpv-min-io                      │ RoleBinding              │
│ directpvdrives.directpv.min.io       │ CustomResourceDefinition │
│ directpvvolumes.directpv.min.io      │ CustomResourceDefinition │
│ directpvnodes.directpv.min.io        │ CustomResourceDefinition │
│ directpvinitrequests.directpv.min.io │ CustomResourceDefinition │
│ directpv-min-io                      │ CSIDriver                │
│ directpv-min-io                      │ StorageClass             │
│ node-server                          │ Daemonset                │
│ controller                           │ Deployment               │
└──────────────────────────────────────┴──────────────────────────┘

DirectPV installed successfully
```

<img width="1840" alt="Screenshot 2023-08-16 at 8 59 47 AM" src="https://github.com/cniackz/public/assets/6667358/68b8e216-3283-4beb-b837-3215fc68af45">

<img width="1840" alt="Screenshot 2023-08-16 at 9 00 07 AM" src="https://github.com/cniackz/public/assets/6667358/6a2afc4d-413d-424e-a303-ebbc6182bb6b">

<img width="1840" alt="Screenshot 2023-08-16 at 9 00 25 AM" src="https://github.com/cniackz/public/assets/6667358/d23b32c2-e740-4997-9703-eb734e4b0a22">

```
E0816 12:56:43.128028   10808 main.go:147] "unable to execute command" err="DirectPVNode.directpv.min.io \"kind-worker4\" is invalid: status.devices: Required value"
```
