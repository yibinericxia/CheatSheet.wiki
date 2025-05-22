## Azure Client (azure-cli)

### Installation
Install kubectl & kubelogin for Kubernetes access
```
az aks install-cli
```
### General info on cloud and account
Show the version of the installed azure-cli
> az --version/-v

List all cloud names with the state of activeness and profile
> az cloud list [--output/-o table]

Set/Switch a cloud to be active
> az cloud set --name/-n cloudName

Login the active cloud (limited to the resource scope)
> az login [-scope scopeName]

Show the active cloud account info
> az account show

List all the cloud account info
> az account list

If needed, subscribe with the id which can be found in the result from "az account list"
> az account set --subscription/-s id

Get a token to access Azure resources (such as database) for the current account (or a specific subscription or tenant)
> az account get-access-token [--resource-type oss-rdbms/data-lake/media] [--subscription/tenant xxxxxx]

### Azure Resource Group
List resource groups
> az group list [-o table]

Show details of a resource group
> az group show --resource-group/-g resourceGroupName

### Azure Kubernetes Service (aks) related info
Get Kubernetes cluster info, such as cluster name, resource group, location, etc.
> az aks list [-o table]

Get credentials to access Kubernetes cluster/service using the cluster name & resource group from "az aks list -o table"
> az aks get-credentials --name/-n clusterName --resource-group/-g resourceGroupName

List node pools in the Kubernetes cluster
> az aks nodepool list --cluster-name clusterName --resource-group resourceGroupName

### Azure Container Registry (acr)
List registry names
> az acr list -o table

Show individual registry instance info
> az acr show --name/-n registryName

Health check (ignore errors)
> az acr check-health -n registryName --yes [--ignore-errors]

List repositories
> az acr repository list -n registryName

Show manifests/tags of a repository (with details order by time)
```
az acr repository show-manifests -n registryName --repository repoName [--detail]
az acr repository show-tags -n registryName --repository repoName [--detail] [--orderby time_desc]
```
or use the following
```
az acr manifest list -r registryName -n imageName
az acr manifest list registryName.azurecr.io/imageName
```

### Azure Blob Storage

List storage accounts in JSON (or in table)
> az storage account list [-o table]

List storage account keys in JSON (or in table)
> az storage account keys list -n accountName [-o table]

List blobs under a container (in table)
> az storage blob list --container-name containerName --account-name accountName --account-key accountKey [-o table]

Upload file
> az storage blob upload --container-name containerName --name blobName --file fileName

Move blob from one storage account to another
> az storage blob copy start --destination-container dst --destination-blob blobName --source-account-name srcA --source-account-key key --source-container srcC --source-blob blobName

## Extensions

### Resource-graph

Query resources requesting some resource fields, such as id, name resourceGroup, etc. (with more conditions)
> az graph query -q "project id, name, resourceGroup, type, location, tags | where type =~ 'microsoft.containerregistry/registries"

### Reference
https://docs.microsoft.com/en-us/cli/azure/reference-index?view=azure-cli-latest