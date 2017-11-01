#Create The private registry secret key
docker login (This step has already been done during the ACR creation. verify it works or else follow the steps of ACR to get docker login)

cat ~/.docker/config.json

Validate that The output of the command looks as below:

{
    "auths": {
        "https://index.docker.io/v1/": {
            "auth": "c3R...zE2"
        }
    }
}

Create a Secret named <b> regsecret </b>

kubectl create secret docker-registry regsecret --docker-server=<yourregistry server name> --docker-username=<your-reghistry username> --docker-password=<your-registry password> --docker-email=<your-email>


