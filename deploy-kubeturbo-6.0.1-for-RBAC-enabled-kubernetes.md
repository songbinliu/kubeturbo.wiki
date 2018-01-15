Suppose kubeturbo is going to be deployed in namespace `turbo`

1. create namespace and a service account
```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: turbo 
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: turbo-user
  namespace: turbo
```

2. cluster role binding for the service account 

```yaml
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1beta1    
metadata:
  name: turbo-all-binding
  namespace: turbo
subjects:
- kind: ServiceAccount
  name: turbo-user
  namespace: turbo
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io  
```

Note1: If openShift version is 3.4, then change the apiVersion to `v1`
```yaml
kind: ClusterRoleBinding
apiVersion: v1   
metadata:
  name: turbo-all-binding
  namespace: turbo
subjects:
- kind: ServiceAccount
  name: turbo-user
  namespace: turbo
roleRef:
  kind: ClusterRole
  name: cluster-admin
```

Note2: If `oadm` is available, then it can be even simpler:
```console
oadm policy add-cluster-role-to-user cluster-admin system:serviceaccount:turbo:turbo-user
```

3. create a configMap for kubeturbo
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: turbo-config
  namespace: turbo
data:
  turbo.config: |-
    {
        "communicationConfig": {
            "serverMeta": {
                "version": "6.0.1",
                "turboServer": "http://10.10.200.80:8080"
            },
            "restAPIConfig": {
                "opsManagerUserName": "administrator",
                "opsManagerPassword": "a"
            }
        }
    }
```

Note: If it is necessary to change the `targetType`, then add `targetConfig` section.
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: turbo-config
  namespace: turbo
data:
  turbo.config: |-
    {
        "communicationConfig": {
            "serverMeta": {
                "version": "6.0.1",
                "turboServer": "http://10.10.200.80:8080"
            },
            "restAPIConfig": {
                "opsManagerUserName": "administrator",
                "opsManagerPassword": "a"
            }
        },
        "targetConfig": {
            "targetName": "http://my.openshift.cluster",
            "targetType": "openshift"
        }
    }
``` 
A full reference of this JSON content can be found [here](https://github.com/songbinliu/kubeturbo/wiki/Assign-privileges-to-kubeturbo-by-Service-Account-(Openshift)).


4. Create a deployment for kubeturbo
```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: kubeturbo
  namespace: turbo
  labels:
    app: kubeturbo
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: kubeturbo
    spec:
      serviceAccount: turbo-user
      containers:
        - name: kubeturbo
          # Replace the image with desired version
          image: vmturbo/kubeturbo:6.0.1
          imagePullPolicy: IfNotPresent
          args:
            - --turboconfig=/etc/kubeturbo/turbo.config
            - --v=2
            # Uncomment the following two args if running in Openshift
            - --kubelet-https=true
            - --kubelet-port=10250
            - --usevmware=true
          volumeMounts:
          - name: turbo-config
            mountPath: /etc/kubeturbo
            readOnly: true
      volumes:
      - name: turbo-config
        configMap:
          name: turbo-config
      restartPolicy: Always
```
Note: If Openshift version is less than 3.6 (kubernetes 1.6), then add another arg for moveAction `--k8sVersion=1.5`