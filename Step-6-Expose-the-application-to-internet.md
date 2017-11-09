After the successfull deployment of the POD, expose the POD as a service which is reachable through public IP address. 

For this, run the following command:

`kubectl create -f ecommercesvc.yaml`

validate the result of the service creation. The result should be as shown below:

![](https://github.com/gkranga/teamcgbb/blob/master/images/Svc%20validate.png)

It will take a few minutes for the external IP to be assigned for the service. Until then the external IP status will be shown as Pending.

After this, open the browser and go to the URL http://external IP:8080/

This should load the tomcat screen

The URL http://external IP:8080/OnlineShoppingPortal will load the application page

![](https://github.com/gkranga/teamcgbb/blob/master/images/App%20Login%20page.png)

