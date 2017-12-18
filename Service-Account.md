1. create service account
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: turbo-user
  namespace: default
```

2. assign role to service account

3. create pod with the service account

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-get-pods 
spec:
  serviceAccount: turbo-user
  tty: false
  containers:
  - name: test-pod
    image: beekman9527/kubelet-pod:latest 
    imagePullPolicy: Always
    args:
    - --v=4
    - --kubeletHttps=false
    - --kubeletPort=10255
```
