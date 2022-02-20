### Kubernetes Command-line Tool (kubectl)

Get namespaces (or a single namespace) (in json or yaml format)
> kubectl get namespaces/ns [single-ns-name] [-o json/yaml]

Get all the cluster info within one namespace (with more details, such as container, image, etc.)
> kubectl get all --namespace/-n namespace-name [-o wide]

Get all pods (or one pod) within one namespace (with labels)
> kubectl get pods [single-pod-name] --namespace/-n namespace-name [--show-labels]

Get all (or one) deployment info within one namespace
> kubectl get deployment [single-deployment-name] --namespace/-n namespace-name

Get endpoints within one namespace (in yaml format)
> kubectl get endpoints --namespace/-n namespace-name [-o yaml]

Get services within one namespace (sorted by timestamp)
> kubectl get services --namespace/-n namespace-name [--sort-by=.metadata.creationTimestamp]

Get ingresses within one namespace
> kubectl get ingresses --namespace/-n namespace-name

Get container logs (streaming) within one namespace
> kubectl logs [-f] pod-name [-c container-name] --namespace/-n namespace-name

Forward one/more local port to a pod to access applications in a cluster
> kubectl port-forward pod-name local_port:remote_port --namespace/-n namespace-name

Get a Bash shell to a running container
> kubectl exec -it [-c container-name] pod-name -namespace/-n namespace-name -- /bin/bash