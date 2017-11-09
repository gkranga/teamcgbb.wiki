Log in to Azure
1. Log in to the Azure portal at http://portal.azure.com.

Create virtual machine
1. Click the **New** button found on the upper left-hand corner of the Azure portal.
2. Select **Compute**, input "Ubuntu" in **Filter**, and then select **Ubuntu Server 17.04**.

![](https://raw.githubusercontent.com/wiki/dazdaz/chirp/images/select-ubuntu-vm.PNG)
Figure 1. create virtual machine

3. Click **Create**, leave all the settings as default.

![](https://raw.githubusercontent.com/wiki/dazdaz/chirp/images/ubuntu-1704.PNG)
Figure 2. select ubuntu 17.04 vm template

4. Enter the virtual machine information. For **Authentication type**, select **Password** and input. Password should have at least 12 character, 1 lower case, 1 upper case, 1 special character that is not '\\' or '-'. When complete, click **OK**.

![](https://raw.githubusercontent.com/wiki/dazdaz/chirp/images/create-vm.PNG)
Figure 3. choose password as authentication type

5. Select a size for the VM. To see more sizes, select View all or change the Supported disk type filter. 
In this case, DS1_V2 Standard should be sufficient. After selection, click **Select**.

![](https://raw.githubusercontent.com/wiki/dazdaz/chirp/images/choose-size.PNG)
Figure 4. choose vm size

6. Under **Settings**, keep the defaults and click **OK**.

If you see this screenshot, you're getting things right (ignore the warning):
![](https://raw.githubusercontent.com/wiki/dazdaz/chirp/images/vm-settings.PNG)
Figure 5. vm settings

7. On the summary page, click **Purchase** to start the virtual machine deployment.
The VM will be pinned to the Azure portal dashboard. Once the deployment has completed, the VM summary automatically opens.

Connect to virtual machine
1. Click the **Connect** button on the virtual machine properties. The connect button displays an SSH connection string that can be used to connect to the virtual machine.
2. Run the following command to create an SSH session. Replace the connection string with the one you copied from the Azure portal.

   > `ssh <your-account-name>@<vm-public-ip-address>`

run the following command on the console:

`sudo apt install -y docker.io`

run the following command to run the container which has all the necessary environment built in to perform the exercises. To understand the details of what is in the environment study the corresponding dockerfile on Dockerhub.

`sudo docker run -tid gkranga/rangaubuntu1`

validate if the container is running with the command:

`sudo docker ps`

from the above command output copy the `container ID` and run the following command to get into the container

`sudo docker exec -ti <container ID> bash`

run the rest of the labs on this console. Ensure that you don's kill this container, throughout the labs. Once you kill the container, all the changes you made into container will be lost.