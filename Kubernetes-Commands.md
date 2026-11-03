### Get common information and logs

Get namespaces (or a single namespace) (in json or yaml format)
> kubectl get namespaces/ns [namespaceName] [-o json/yaml]

Get all (or a set of) the cluster resource info within one namespace (with more details, such as container, image, etc.)
> kubectl get all/[pods,svc] --namespace/-n namespacName [-o wide]

Get all pods (or pods via labels, e.g. key with serviceName) in all namespaces (with labels)
> kubectl get pods [-l key=myServiceName] --all-namespaces/-A [--show-labels]

Get all pods (or one pod) within one namespace (with labels)
> kubectl get pods/po [podName] --namespace/-n namespaceName [--show-labels]

Check all (or one) pod state and its container info
> kubectl describe pods [podName] --namespace/-n namespaceName

Get all detailed information on a pod in yaml format
> kubectl get pod podName --namespace/-n namespaceName -o yaml

Get all (or one) deployment info within one namespace
> kubectl get deployments/deploy [deploymentName] --namespace/-n namespaceName

Check all (or one) deployment state
> kubectl describe deploy [deploymentName] --namespace/-n namespaceName

Get all (or one) ReplicaSet info within one namespace
> kubectl get replicasets/rs [rsName] --namespace/-n namespaceName

Check all (or one) ReplicaSet state
> kubectl describe rs [rsName] --namespace/-n namespaceName

Get endpoints within one namespace (in yaml format)
> kubectl get endpoints/ep --namespace/-n namespaceName [-o yaml]

Check all (or one) endpoints state
> kubectl describe ep [epName] --namespace/-n namespaceName

Get services for IP, ports, etc within one namespace (sorted by timestamp)
> kubectl get services/svc --namespace/-n namespaceName [--sort-by=.metadata.creationTimestamp]

Check all (or one) servicee state
> kubectl describe svc [svcName] --namespace/-n namespaceName

Get list of events by kind/serviceName and check details in one event
> kubectl get events --namespace/-n namespaceName --field-selector involvedObject.kind=Pod[,involvedObject.name=podName]

> kubectl get events --namespace/-n namespaceName --field-selector involvedObject.name=serviceName

> kubectl describe eventObject --namespace/-n namespaceName

Get ingresses within one namespace
> kubectl get ingresses/ing --namespace/-n namespaceName

Check all (or one) ingress state
> kubectl describe ing [ingressName] --namespace/-n namespaceName

Get ConfigMap within one namespace
> kubectl get configmaps/cm --namespace/-n namespaceName

Check all (or one) ConfigMap information
> kubectl describe cm [cmName] --namespace/-n namespaceName

Get Helm Release within one namespace (for one pod)
> kubectl get hr --namespace/-n namespaceName [podName]

View all (or one) Helm Release information
> kubectl describe hr [podName] --namespace/-n namespaceName

View cron jobs and jobs
> kubectl get cronjob --namespace/-n namespaceName

> kubectl get jobs --namespace/-n namespaceName

Get all secrets (or one) within one namespace (with detailed contents)
> kubectl get secret [secretName] --namespace/-n namespaceName [-o jsonpath='{.data}']

View all (or one) secret information
> kubectl describe secret [secretName] --namespace/-n namespaceName -o jsonpath='{.data}'

Create secret given in the command or from a file with the type of Opaque
> kubectl create secret generic secretName --from-literal=secretName=secretvalue --namespace/-n namespaceName
> kubectl create secret generic secretName --from-file=fileName --namespace/-n namespaceName

Decode the password/secret, e.g. thePasswordString
> echo 'thePasswordString' | base64 --decode

Show top pods (or the individual pod) with their resource monitoring metrics, such as cpu and memory usage 
> kubectl top pod [podName] --namespace/-n namespaceName

Get the API resources with their short name, version, namespaced status, kind, etc
> kubectl api-resources

> kubectl api-vversions

Get pod container logs (streaming) within one namespace
> kubectl logs [-f] podName [-c containerName] --namespace/-n namespaceName

### Kong Plugin

Get all Kong plugins
> kubectl get kongplugins -A

Get cluster scoped Kong Ingress Controller Gateway Plugin configurations, such as rate limit, request size, etc.
> kubectl get kongclusterplugin [pluginName] [-o yaml/json]
> kubectl describe kongclusterplugin [pluginName] 

### Copy files/directories from or to container

Copy from src to dest (format for container file is namespaceName/podName:/path/to/file)
> kubectl cp src dest

Copy a pod file from a container to local
> kubectl exec -n namespaceName podName -- tar cf - /path/to/pod/file | tar xf - -C /path/to/local/file

Copy a local file to a remote pod in namespace
> tar cf - /path/to/local/file | kubectl exec -i -n namespaceName podName -- tar xf - -C /path/to/pod/file

### Get access to container/application

Forward one/more local port to a pod or service to access applications in a cluster
> kubectl port-forward podName localPort:remotePort --namespace/-n namespaceName

> kubectl port-forward svc/serviceName localPort:remotePort --namespace/-n namespaceName

Get a shell (or particularly Bash) to a running container
> kubectl exec -it [-c containerName] podName -namespace/-n namespaceName -- /bin/sh(/bash)

### More operations

Deploy or rescale deployment to N
> kubectl scale deploy deployName -namespace/-n namespaceName --replicas=N

Delete a particular pod
> kubectl delete pod podName -namespace/-n namespaceName 

Delete a particular ConfigMap
> kubectl delete cm cmName -n namespaceName

Edit deployment on image tag, etc.
> kubectl edit deployment -n namespaceName deployName

Edit ConfigMap on environment settings
> kubectl edit cm -n namespaceName serviceCMName

Inspect and manage resources using rollout
> kubectl rollout history deployment/deploymentName -n namespace
> kubectl rollout history deployment/deploymentName -n namespace --revision=xx
> kubectl rollout restart deployment/deploymentName
> kubectl rollout resume deployment/deploymentName