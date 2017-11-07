On the SSH terminal of the Ubuntu VM created in the previous step, run the following commands:
1) Set up `az login `from the VM. type the command `az login` which will show the code using which authenticate the device in the browser at http://aka/ms/devicelogin. After the successful login the screen should appear as below:


`[
  {
    "cloudName": "AzureCloud",
    "id": <d>"7ca97a71-5d21-4096-a9d4-572fcc338a95"</d>,
    "isDefault": true,
    "name": "Microsoft Azure Internal Consumption",
    "state": "Enabled",
    "tenantId": "72f988bf-86f1-41af-91ab-2d7cd011db47",
    "user": {
      "name": "a869fefd-8299-43b1-ab70-908644eac141",
      "type": "servicePrincipal"
    }
  }
]
`

Run the command `**az account show**` to verify that the above output is shown again. Copy the value between the quotes of the key id


2) Set up the service Principal: (This is a one time activity which generates appId (called as service principal) and the client secret. If you have already created the serviceprincipal, reuse the same serviceprincipal and the cleint secret to set up the kubernetes cluster. 

Run the following command 
`az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/7ca97a71-5d21-4096-a9d4-572fcc338a95"`

Output of the above command:

    {
      "appId": "a869fefd-8299-43b1-ab70-908644eac141",
      "displayName": "azure-cli-2017-04-13-17-06-35",
      "name": "http://azure-cli-2017-04-13-17-06-35",
      "password": "xxxxxxxxxxxxxxxxxx",
      "tenant": "72f988bf-86f1-41af-91ab-2d7cd011db47"
    }

Note: appId is the serviceprincipal and password is the service secret. This must be provided while creating the kubernetes cluster.

3) Confirm your serviceprincipal by running the following commands in the new shell

`az login --service-principal -u <your app Id> -p <your password> --tenant <your tenant id>` 

`az account show`
 
4) Create Resource Group and a Container Service using Kubernetes

        az group create --name <your choice of name> --location westus
    
        az acs create --name=<your choice of cluster name> --resource-group=<resource group name from the above> --dns-prefix=<your choice of DNS prefix name> --orchestrator-type=kubernetes --ssh-key-value ~/.ssh/id_rsa.pub --admin-username=azureuser --master-count=1 --agent-count=2 --agent-vm-size=Standard_D1_v2
    
5) It will take about 20 min to provision the cluster. Go to the next steps of the labs and dont forget to run the following command after the cluster has been provisioned.

`az acs kubernetes get-credentials --resource-group=<your resource group name> --name=<your cluster name>`

6) Confirm the nodes have been created

` kubectl get nodes` 
(should show the cluster nodes)
