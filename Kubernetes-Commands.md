### Kubernetes Command-line Tool (kubectl)

Get namespaces (or a single namespace) (in json or yaml format)
> kubectl get namespaces/ns [namespaceName] [-o json/yaml]

Get all the cluster info within one namespace (with more details, such as container, image, etc.)
> kubectl get all --namespace/-n namespacName [-o wide]

Get all pods (or one pod) within one namespace (with labels)
> kubectl get pods [single-pod-name] --namespace/-n namespaceName [--show-labels]

Get all (or one) deployment info within one namespace
> kubectl get deployment [deploymentName] --namespace/-n namespaceName

Get endpoints within one namespace (in yaml format)
> kubectl get endpoints --namespace/-n namespaceName [-o yaml]

Get services within one namespace (sorted by timestamp)
> kubectl get services --namespace/-n namespaceName [--sort-by=.metadata.creationTimestamp]

Get ingresses within one namespace
> kubectl get ingresses --namespace/-n namespaceName

Get container logs (streaming) within one namespace
> kubectl logs [-f] podName [-c containerName] --namespace/-n namespaceName

Forward one/more local port to a pod to access applications in a cluster
> kubectl port-forward podName localPort:remotePort --namespace/-n namespaceName

Get a Bash shell to a running container
> kubectl exec -it [-c containerName] podName -namespace/-n namespaceName -- /bin/bash