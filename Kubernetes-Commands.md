### Kubernetes Command-line Tool (kubectl)

Get namespaces (or a single namespace) (in json or yaml format)
> kubectl get namespaces/ns [single-ns-name] [-o json/yaml]

Get all the cluster info within one namespace (with more details, such as container, image, etc.)
> kubectl get all --namespace/-n NamespaceName [-o wide]

Get pods (or a pod) within one namespace (with labels)
> kubectl get pods [single-pod-name] --namespace/-n NamespaceName [--show-labels]

Get all (or one) deployment info within one namespace
> kubectl get deployment --namespace/-n NamespaceName [DeploymentName]

Get endpoints within one namespace (in yaml format)
> kubectl get endpoints --namespace/-n NamespaceName [-o yaml]

Get services within one namespace (sorted by timestamp)
> kubectl get services --namespace/-n NamespaceName [--sort-by=.metadata.creationTimestamp]

Get ingresses within one namespace
> kubectl get ingresses --namespace/-n NamespaceName

Get container logs (streaming) within one namespace
> kubectl logs [-f] PodName [-c ContainerName] --namespace/-n NamespaceName

Forward one/more local port to a pod to access applications in a cluster
> kubectl port-forward PodName local_port:remote_port --namespace/-n NamespaceName

Get a Bash shell to a running container
> kubectl exec -it [-c ContainerName] PodName -namespace/-n NamespaceName -- /bin/bash