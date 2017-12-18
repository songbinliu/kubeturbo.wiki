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
  name: kubeturbo
spec:
  serviceAccount: turbo-user
  containers:
  - name: kubeturbo
    image: vmturbo/kubeturbo:6.0
    command:
      - /bin/kubeturbo 
    args:
      - --v=2
      - --turboconfig=/etc/kubeturbo/turbo.conf
      - --usevmware=false
      - --kubelet-https=true
      - --kubelet-port=10250
    volumeMounts:
    - name: turbo-config
      mountPath: /etc/kubeturbo
      readOnly: true
  volumes:
  - name: turbo-config
    configMap:
      name: turbo-config
```