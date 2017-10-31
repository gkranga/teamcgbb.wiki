On the SSH terminal of the Ubuntu VM created in the previous step, run the following commands:
1) set up az login from the VM. type the command <az login> which will show the code using which authenticate the device in the browser at http://aka/ms/devicelogin. After the successful login the screen should appear as below




1) az group create --name <your choice of name> --location westus

2) az acs create --name=<your choice of cluster name> --resource-group=<resource group name from the above> --dns-prefix=<your choice of DNS prefix name> --orchestrator-type=kubernetes --ssh-key-value ~/.ssh/id_rsa.pub --admin-username=azureuser --master-count=1 --agent-count=2 --agent-vm-size=Standard_D1_v2

It will take about 20 min 