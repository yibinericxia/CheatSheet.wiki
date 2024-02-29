### ErrImagePull & ImagePullBackOff
ErrImagePull is the status when Kubernetes tries to pull an image for a container but fails. ImagePullBackOff is a Kubernetes waiting status with a grace period of increased back-off for retrying to pull the image again. Pod has not started yet.

### CrashLoopBackOff
a Kubernetes state representing a restart loop in a pod: a container in the pod is started, but crashes and is then restarted, over and over again. Depending restartPolicy, a container restarts with the delay of BackOff time

### Release Reconciliation
If the release reconciliation failed, we can use 
```
kubectl get hr [myServiceName]
```
to check if helm release upgrade retries exhausted and then check further for the details with
```
kubectl describe hr [myServiceName]
```

We can also use 
```
kubectl get events -n myNamespaceName --field-selector involvedObject.name=myServiceName
```
to check whether there is any issues in the pod deployment.

