### Azure Client (azure-cli)

Show the version of the installed azure-cli
> az --version/-v

List all cloud names with the state of activeness and profile
> az cloud list [--output/-o table]

Set/Switch a cloud to be active
> az cloud set --name/-n CloudName

Login the active cloud
> az login

Show the active cloud account info
> az account show

List the active cloud account info
> az account list

Subscribe if needed
> az account set --subscription/-s id (id can be found in the result of "az account list")

Show Kubernetes cluster info, such as service name & resource group
> az aks list [-o table]

Get credentials to access Kubernetes cluster/service
> az aks get-credentials --name/-n ClusterName --resource-group/-g ResourceGroupName

List node pools in the Kubernetes cluster
> az aks nodepool list --cluster-name ClusterName --resource-group ResourceGroupName

### Reference
https://docs.microsoft.com/en-us/cli/azure/reference-index?view=azure-cli-latest