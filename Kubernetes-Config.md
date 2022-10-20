### Get installed kubectl version (client)
```
kuberctl version [--client]
```

### Set a cluster entry in the kubeconfig (using a certificate file)
```
kubectl config set-cluster clusterName --server=serverHost [--certificate-authority=caFilename]
```

### Set a new user credentials to add authentication to kubeconfig with certificate file, base64-encoded data access token or username/password
```
kubectl config set-credentials userName --auth-provider=oidc --client-certificate=certFilename --client-key=keyFilename
kubectl config set-credentials userName --auth-provider=oidc --auth-provider-arg=... --token=...
kubectl config set-credentials userName --username=... --password=...
```

### Set a context for the user in the cluster
```
kubectl config set-context contextName --cluster=clusterName --user=userName
```

### View config settings (with the current context only)
```
kuberctl config view [--minify]
```

### Get current context
```
kubectl config current-context
```

### Get all contexts
```
kubectl config get-contexts
```

### Use/Switch context
```
kubectl config use-context contextName/clusterName
```

### Remove a user/context/cluster
```
kubectl config unset users.userName
kubectl config unset contexts.contextName
kubectl config unset clusters.clusterName
```

You may need to re-login, such as "az login", "az aks get-credentials" [commands](https://github.com/yibinericxia/CheatSheet/wiki/azure) if you use the Azure cloud.

