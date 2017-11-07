
1. Log in to the Azure portal at http://portal.azure.com.
2. create a Ubuntu VM (any version) though the portal. Provide appropriate userid/password
3. Connect to the VM using putty.

run the following command on the console:

`sudo apt install -y docker.io`

run the following command to run the container which has all the necessary environment built in to perform the exercises. To understand the details of what is in the environment study the corresponding dockerfile on Dockerhub.

`sudo docker run -tid gkranga/rangaubuntu1`

validate if the container is running with the command:

`sudo docker ps`

from the above command output copy the <container ID> and run the following command to get into the container

`sudo docker exec -ti <container ID> bash`

run the rest of the labs on this console.