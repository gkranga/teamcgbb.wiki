Perform the following steps to create and configure Azure Database for MySQL used by this app:

### Step A –

Create an Azure Database for MySQL server by using the Azure portal
Please refer to [https://docs.microsoft.com/en-us/azure/mysql/quickstart-create-mysql-server-database-using-azure-portal](https://docs.microsoft.com/en-us/azure/mysql/quickstart-create-mysql-server-database-using-azure-portal) for creation of database
** Please ensure that database is created in the same resource group and location as the app. This consideration reduces database latency across geo

### Step B -

We need to setup firewall settings for the app to access the database. In the Azure Database for MySQL settings blade Under the Firewall rules heading, select the blank text box in the Rule Name column to begin creating the firewall rule. 
For this Quick start, let's allow all IP addresses into the server by filling in boxes in each column with the following values:

Rule name -  AllowAllIps

Start IP -   0.0.0.0

End IP   -   255.255.255.255

Alternatively: you can choose to allow only the 10.x.x.x IP range of the kubernetes vnet.

Allowing all IP addresses is not secure. This example is provided for simplicity, but in a real-world scenario, you need to know the precise IP address ranges to add for your applications and users. 
Please refer to [https://docs.microsoft.com/en-us/azure/mysql/howto-manage-firewall-using-portal](https://docs.microsoft.com/en-us/azure/mysql/howto-manage-firewall-using-portal)


### Step C – 

Connect to the database created in step 1 using cloudshell and run the command 
`mysql -h <<hostname>>` -p
refer to the screen shot below
![](https://github.com/gkranga/teamcgbb/blob/master/images/mysql%20password%20prompt.png)

enter the password you had provided when provisioning the mysql DB.

![](https://github.com/gkranga/teamcgbb/blob/master/images/mysql%20login%20screen.png)

after the successful login you will get the mysql prompt

run the query `show databases;` and verify that you are getting responses.

![](https://github.com/gkranga/teamcgbb/blob/master/images/showdatabases.png)


### Step D -
Now run the command `create database <<your database>>` to create a database of your choice of name 

Now you are all set to run the application and connect to the database. 

### Step E (This step should be executed before the first run of the application) - 

Before we go ahead and use the application even for signup of a new account we need to execute following queries against our database\schema using on the mysql prompt on cloud shell:

**insert into role values(1,'USER');**

**insert into role values(2,'ADMIN');**

**insert into products values('S001','Java',150,20);**

**insert into products values('S002','Java8',160,1);**

**insert into products values('S003','node',170,0);**

**insert into products values('S004','angular',180,2);**

**insert into products values('S005','jsp',190,5);**

**insert into products values('S006','spring',120,10);**

**insert into products values('S007','hibernate',110,19);**

