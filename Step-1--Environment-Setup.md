Log in to Azure
1. Log in to the Azure portal at http://portal.azure.com.

Create virtual machine
1. Click the **New** button found on the upper left-hand corner of the Azure portal.
2. Select **Compute**, input "Ubuntu" in **Filter**, and then select **Ubuntu Server 17.10**.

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


### Install azure CLI and perform the following environemnt set up steps
This allows you to use the az commands to manage Azure from the shell.

`echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ wheezy main" | sudo tee /etc/apt/sources.list.d/azure-cli.list`

`sudo apt-key adv --keyserver packages.microsoft.com --recv-keys 417A0893`

`sudo apt-get install apt-transport-https`

`sudo apt-get update && sudo apt-get install azure-cli`

`sudo apt install docker.io`

`sudo add-apt-repository ppa:webupd8team/java`

`sudo apt-get update`

`sudo apt-get install oracle-java9-installer`

<I> The above command will show the UI with, accept with yes and proceed</I>
sudo apt-get install maven
cd
ssh-keygen -t rsa
<I>
<b>the above command will prompt for your keyboard response 2 times with the following console output</b>
Enter file in which to save the key (/home/b/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
<b>Hit the enter key for both the prompt
</I>

curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x ./kubectl
mv ./kubectl /usr/local/bin/kubectl


</pre>