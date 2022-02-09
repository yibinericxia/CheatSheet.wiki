### Kubernetes Command-line Tool (kubectl)

Get namespaces
> kubectl get namespaces

Get all the cluster info within one namespace
> kubectl get all --namespace/-n NamespaceName

Get pods within one namespace
> kubectl get pods --namespace/-n NamespaceName

Get deployment info within one namespace
> kubectl get deploy --namespace/-n NamespaceName

Get endpoints within one namespace
> kubectl get endpoints --namespace/-n NamespaceName

Get ingresses within one namespace
> kubectl get ingresses --namespace/-n NamespaceName

Get container logs within one namespace
> kubectl logs PodName [-c ContainerName] --namespace/-n NamespaceName

Forward one/more local port to a pod to access applications in a cluster
> kubectl port-forward PodName local_port:remote_port --namespace/-n NamespaceName

Get a Bash shell to a running container
> kubectl exec -it [-c ContainerName] PodName -namespace/-n NamespaceName -- /bin/bash