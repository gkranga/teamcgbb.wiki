# Step A: Configure the environment to connect to docker hub with your username and password

If you have not created a userlogin go ahead and create the userlogin on dockerhub.com

execute the following lines on the console of the container:

DOCKER_REGISTRY_SERVER=https://index.docker.io/v1/
DOCKER_USER=<<your dockerhub username>>
DOCKER_EMAIL=<<your emailid>>
DOCKER_PASSWORD=<<your dockerhub password>>

Now run the following command:

kubectl create secret docker-registry myregistrykey \
  --docker-server=$DOCKER_REGISTRY_SERVER \
  --docker-username=$DOCKER_USER \
  --docker-password=$DOCKER_PASSWORD \
  --docker-email=$DOCKER_EMAIL
#Step B: Deploy the container on kubernetes

run the following command 

kubectl create -f ecommerce.yml
![](https://github.com/gkranga/teamcgbb/blob/master/images/deploy%20pod.png)

validate that the pod is deployed successfully. It will take some time for the image to be pulled and the final status should be shown as below:

![](https://github.com/gkranga/teamcgbb/blob/master/images/validate%20pod%20deploy.png)




