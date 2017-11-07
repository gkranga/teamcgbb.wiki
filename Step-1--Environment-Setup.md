
1. Log in to the Azure portal at http://portal.azure.com.
2. Click on azure shell and run the following commands to deploy the container in Azure container instance. This container has the pre-provisioned environment and tools which will be used to build the Java application and work on the rest of this project.

`az group create --name <<resource group name>> --location westus`

`az container create --name ubuntucontainer --image gkranga/rangaubuntu1 --resource-group <<resource group name given above>> --ip-address public`

`az container show --name ubuntucontainer --resource-group <<resource group name given above>>`

