### Get installed kubectl version (client)
```
kuberctl version [--client]
```

### View config settings
```
kuberctl config view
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

