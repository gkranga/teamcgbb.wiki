# Pushing Image to Azure Container Registry (ACR)
In this lab, we'll be pushing the registry to ACR. Conceptually, the steps actually apply to other registry options as well.
1. First of all, create the ACR in your Azure Subscription. To do that, go to the [Azure portal](https://portal.azure), press the "+ New" button, choose "Containers", then choose "Azure Container Registry". 

On the "Create container registry" blade, define the registry name, choose appropriate. resource group.
Choose "Enable" on the "Admin user" option. Leave the SKU to "Standard".

2. Once the ACR is created, navigate to the "Access keys" menu under "Settings" section, note down the "Username" and "password". 

3. Return to your Putty, login to your ACR with the following command, with the (username) and (password) from above step:
> `docker login (youracr).azurecr.io -u (username) -p (password)`

You'll get the "Login succeeded" message if you provide the right credential. 

4. Type the following to retrieve list of your docker images in your localhost
> sudo docker image ls 

Copy the Image ID of your ecomm image.


5. You'll need to tag your docker image before pushing it to registry. To do that:
> `docker tag (eComm IMAGE ID) (youracr).azurecr.io/samples/chirp`

> `docker push (youracr).azurecr.io/teamc/ecomm`

If everything goes well, it will take some time to push the image bits to your ACR. You'll get this in few moments:


6. You can go to [Azure Portal](https://portal.azure.com) now and click "Repositories" menu under "Services", you should see your image successfully stored in your ACR.
![](https://raw.githubusercontent.com/wiki/dazdaz/chirp/images/chripacrrepository.JPG)
