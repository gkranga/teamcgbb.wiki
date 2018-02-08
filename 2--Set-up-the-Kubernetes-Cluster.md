On the terminal of the container from the previous step, run the following commands:
1) Set up `az login `from the VM. type the command `az login` which will show the code using which authenticate the device in the browser at http://aka.ms/devicelogin. After the successful login the screen should appear as below:

```
[
  {
    "cloudName": "AzureCloud",
    "id": "xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx",
    "isDefault": true,
    "name": "Microsoft Azure Internal Consumption",
    "state": "Enabled",
    "tenantId": "yyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyy",
    "user": {
      "name": "zzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzz",
      "type": "servicePrincipal"
    }
  }
]
```

Run the command `az account show` to verify that the above output is shown again. In the output above:
a) xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx is subscriptionID
b) yyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyy is tenantId
c) zzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzz is service Principal.
The above output shows that the service principal has already been created. If the service principal needs to be created newly then follow the step 2.

2) Set up the service Principal: (This is a one time activity which generates appId (called as service principal) and the client secret. If you have already created the serviceprincipal skip this step). 

Run the following command:
 
`az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/<<xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx from previous step>>"`


Output of the above command:

    {
      "appId": "zzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzz",
      "displayName": "azure-cli-2017-04-13-17-06-35",
      "name": "http://azure-cli-2017-04-13-17-06-35",
      "password": "pppppppppppppppppp",
      "tenant": "yyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyy"
    }

Note: appId is the serviceprincipal and password is the service secret. This must be provided while creating the kubernetes cluster.

3) Confirm your serviceprincipal by running the following commands in the new shell

`az login --service-principal -u <zzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzz> -p <pppppppppppppppppp> --tenant <yyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyy>` 

`az account show`
 
4) Create Resource Group and a Container Service using Kubernetes

`az group create --name <your choice of name> --location westus`

`az acs create -n <<your choice of clustername>> -g <<resourceGroupName from above>> --dns-prefix=<<your choice >> --orchestrator-type=kubernetes --ssh-key-value=~/.ssh/id_rsa.pub --admin-username=<<any username serverlogin>> --master-count=1 --agent-count=2 --agent-vm-size=Standard_D1_v2 --service-principal=<<zzzzzzz-zzzz-zzzz-zzzz-zzzzzzzzz>> --client-secret=<<pppppppppppppppppp>>`
   

Note: id_rsa.pub file above is the public key of the key pair and it must be in the Openssh format. If you have generated the key pair using puttygen on windows it generates .ppk (private) and .pem(publickkey) files which are not openssh format. To convert the .pem to openssh format. Load the .ppk file into puttygen and copy the key from the puttygen UI into the file and save as id_rsa.pub and then transfer the file to the target client machine from which the az commands will be run.

5) It will take about 20 min to provision the cluster. Go to the next steps of the labs and dont forget to run the following command after the cluster has been provisioned.

`az acs kubernetes get-credentials --resource-group=<your resource group name> --name=<your cluster name>`

6) Confirm the nodes have been created

` kubectl get nodes` 
(should show the cluster nodes)

Now you are all set to deploy the ecommerce portal java application
