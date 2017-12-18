1. create service account
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: turbo-user
```

2. assign role to service account
`kubeturbo` needs `cluster-admin` role, so the service account should be assigned with `cluster-admin` role.

```bash
oadm policy add-cluster-role-to-user cluster-admin system:serviceaccount:<projectName>:turbo-user
```

3. create pod with the service account

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-get-pods 
spec:
  serviceAccount: turbo-user
  containers:
  - name: test-pod
    image: beekman9527/kubelet-pod:latest 
    imagePullPolicy: Always
    args:
    - --v=4
    - --kubeletHttps=false
    - --kubeletPort=10255
```