## 1. Create service account ##
In a designed namespace, create a service account:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: turbo-user
```
 create it by:
```console
oc create -f my-sa.yaml -n <my-namespace>
```

## 2. Assign role to service account ##
`kubeturbo` needs `cluster-admin` role, so the service account should be assigned with `cluster-admin` role.

```bash
oadm policy add-cluster-role-to-user cluster-admin system:serviceaccount:<my-namespace>:turbo-user
```

## 3. create pod with the service account ##
Create the pod with turbo-user service account, instead of the defaultservice account:

```yaml
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: turbo-config
data:
    turbo.conf: |
        {"communicationConfig":{"serverMeta":{"version":"6.0.2","turboServer":"https://107.115.247.68"},"restAPIConfig":{"opsManagerUserName":"administrator","opsManagerPassword":"*********"}},"targetConfig":{"probeCategory":"CloudNative","targetType":"Kubernetes","address":"https://openshift","username":"kube.user","password":"kube.passwd"}}

---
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

4. Others
 The full configuration json for kubeturbo contains `communicationConfig` and `targetConfig `.
 For kubeturbo 6.0.1+, the `targetConfig` sections can be omitted.

```JSON
{
	"communicationConfig": {
		"serverMeta": {
                        "version": "6.1.0-SNAPSHOT",
			"turboServer": "http://localhost:8080"
		},
		"restAPIConfig": {
			"opsManagerUserName": "administrator",
			"opsManagerPassword": "a"
		}
	},
	"targetConfig": {
		"probeCategory":"CloudNative-gke1.6-1",
		"targetType":"Kubernetes-gke",
		"targetName":"https://gke.1.7.8.songbin",
		"username":"kube.user",
		"password":"kube.passwd"
	}
}

```