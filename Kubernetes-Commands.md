### Get common information and logs

Get namespaces (or a single namespace) (in json or yaml format)
> kubectl get namespaces/ns [namespaceName] [-o json/yaml]

Get all (or a set of) the cluster resource info within one namespace (with more details, such as container, image, etc.)
> kubectl get all/[pods,svc] --namespace/-n namespacName [-o wide]

Get all pods (or one pod) within one namespace (with labels)
> kubectl get pods [single-pod-name] --namespace/-n namespaceName [--show-labels]

Get all (or one) deployment info within one namespace
> kubectl get deployment [deploymentName] --namespace/-n namespaceName

Get endpoints within one namespace (in yaml format)
> kubectl get endpoints --namespace/-n namespaceName [-o yaml]

Get services for IP, ports, etc within one namespace (sorted by timestamp)
> kubectl get services/svc --namespace/-n namespaceName [--sort-by=.metadata.creationTimestamp]

Get ingresses within one namespace
> kubectl get ingresses --namespace/-n namespaceName

Get pod and its container info
> kubectl describe pods podName --namespace/-n namespaceName

Get the API resources with their short name, version, namespaced status, kind, etc
> kubectl api-resources

> kubectl api-vversions

Get pod container logs (streaming) within one namespace
> kubectl logs [-f] podName [-c containerName] --namespace/-n namespaceName

### Get access to container/application

Forward one/more local port to a pod or service to access applications in a cluster
> kubectl port-forward podName localPort:remotePort --namespace/-n namespaceName

> kubectl port-forward svc/serviceName localPort:remotePort --namespace/-n namespaceName

Get a shell (or particularly Bash) to a running container
> kubectl exec -it [-c containerName] podName -namespace/-n namespaceName -- /bin/sh(/bash)

### More operations

Delete a particular pod
> kubectl delete pod podName -namespace/-n namespaceName 