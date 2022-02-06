### AZ Client (azure-cli)

List all cloud names with the state of activeness and profile
> az cloud list [-o table]

Set a cloud to be active
> az cloud set -n CloudName

Login the active cloud
> az login

Show the active cloud account info
> az account list

Subscribe if needed
> az account set --subscription <id> (id can be found in the result of "az account list"

Show Kubernetes info, such as service name & resource group
> az aks list [-o table]

Get credentials to access Kubernetes cluster
> az aks get-credentials -n ServiceName -g ResourceGroupName


