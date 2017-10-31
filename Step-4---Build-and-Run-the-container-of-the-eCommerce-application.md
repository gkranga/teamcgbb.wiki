On the development VM perform the following tasks:

1) mkdir teamc
2) cd teamc
3) git clone https://github.com/gkranga/teamcgbb
4) cd teamcgbb/OnlineShoppingPortal/src/main/resources
5) Edit the file <ds-hibernate-cfg.propertiesusing> your choice of editor.

change the following lines in the config file:
a) ds.url=jdbc:mysql://localhost:3306/buddy1 to be changed to the connection string obtained from the previous DB configuration step. This line will appear as below

ds.url=jdbc:mysql://teamcranga.mysql.database.azure.com:3306/teamc?verifyServerCertificate=true&useSSL=true&requireSSL=false

b) configure 
ds.username=<username@servername>
ds.password=<your password>

6) cd ~/teamc/teamcgbb/OnlineShoppingPortal
7) mvn clean install
The above will build the app and the Build  success should show up on the console

8) cp ~/teamc/teamcgbb/OnlineShoppingPortal/target/OnlineShoppingPortal.war ~/teamc/teamcgbb/OnlineShoppingPortal/coontainer/

9) sudo docker build -t <username>/ecomm:latest .

10) sudo docker run -tid -p 8080:8080 <username>/ecomm:latest

11) sudo docker ps (verify that the container is running)

12) open the firewall ports on Azure portal for port 8080 on the VM

13) http://publicip:8080/OnlineShoppingPortal (verify that the shopping portal is available

14) Perform the SQL queries in the DB as per the DB instruction steps and validate if user registration is possible. Login into user and experience the ecomm app

