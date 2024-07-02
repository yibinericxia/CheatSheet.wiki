### ErrImagePull & ImagePullBackOff
ErrImagePull is the status when Kubernetes tries to pull an image for a container but fails. ImagePullBackOff is a Kubernetes waiting status with a grace period of increased back-off for retrying to pull the image again. Pod has not started yet.

### CrashLoopBackOff
a Kubernetes state representing a restart loop in a pod: a container in the pod is started, but crashes and is then restarted, over and over again. Depending restartPolicy, a container restarts with the delay of BackOff time

### Release Reconciliation
If the release reconciliation failed, we can use the following command with the service name
```
kubectl get hr [serviceName]
```
to check if its helm release upgrade retries exhausted and then check further for the details with
```
kubectl describe hr [serviceName]
```

We can also use 
```
kubectl get events -n namespaceName --field-selector involvedObject.name=serviceName
```
to check whether there is any issues in the pod deployment.

### Pod Restart
If a pod keeps restarting, we can check the error code in the last state
```
kubectl describe pod thatPodName [-n namespaceName]
```
or seek help from Grafana or application insights on metrics data for details
