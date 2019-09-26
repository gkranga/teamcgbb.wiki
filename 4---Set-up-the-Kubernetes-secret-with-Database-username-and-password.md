On the console of the container from step1 run the following commands:

From the previous step, copy the following data points:
1) The JDBC URL for connecting to the database. Copy the text as shown in the highlighted section of the text. In the coped string, replace the **{your_database}** with the name of your choice. Note that this is the same name you should configure while creating the DB in the database creation step.
![](https://github.com/gkranga/teamcgbb/blob/master/images/JDBC.png)
2) username of the DB
![](https://github.com/gkranga/teamcgbb/blob/master/images/DB%20Username.png)
3) mysql password that you have configured.

Now run the following commands to get the base 64 encoding of the above 3 data (url, username & password)

echo -n "jdbc url edited from the above" | base64

echo -n "username from the above" | base64

echo -n "mysql password" | base64

copy paste the output of the above in any file/note (ensure that you don't add any extra spaces while copying)

Perform the following steps


1) mkdir teamc
2) cd teamc
3) git clone https://github.com/gkranga/teamcgbb
4) cd teamcgbb/OnlineShoppingPortal/kube
5) Edit the file secret.yml using your choice of editor.

against the 3 keys "username", "password" and "url" paste the corresponding values from above and save the file. Ensure that you don't have any extra spaces at the end or beginning of the text being pasted. The edited file would look as give below
![](https://github.com/gkranga/teamcgbb/blob/master/images/secret%20yaml.png)

 run the following command

`kubectl create -f ./secret.yml`

validate that the secrets are properly configured by running the command 

`kubectl get secret mysecret -o yaml`
![](https://github.com/gkranga/teamcgbb/blob/master/images/secret%20validate.png)

