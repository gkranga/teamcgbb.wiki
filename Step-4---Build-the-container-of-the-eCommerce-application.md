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

6) cd ~/teamcgbb/OnlineShoppingPortal
7) 