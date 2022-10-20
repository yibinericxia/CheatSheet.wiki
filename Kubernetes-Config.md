### Get installed kubectl version (client)
```
kuberctl version [--client]
```

### Set a cluster entry in the kubeconfig
```
kubectl config set-cluster clusterName --server=serverHost
```

### Set a new user credentials to add authentication to kubeconfig with token or username/password
```
kubectl config set-credentials userEntryName --auth-provider=oidc --auth-provider-arg=... --token=...
kubectl config set-credentials userEntryName --username=... --password=...
```

### Set a context for the user in the cluster
```
kubectl config set-context userEntryName --cluster=clusterName --user=userEntryName
```

### View config settings (with the current context only)
```
kuberctl config view [--minify]
```

### Get current context
```
kubectl config current-context
```

### Get contexts
```
kubectl config get-contexts
```

### Use/Switch context
```
kubectl config use-context contextName/clusterName
```
You may need to re-login, such as "az login & az aks get-credentials ..." for Azure cloud.

