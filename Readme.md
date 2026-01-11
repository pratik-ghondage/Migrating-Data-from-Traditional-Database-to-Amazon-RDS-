# Migrating Data from Traditional Database (EC2) to Amazon RDS (MariaDB)

## Introduction

In traditional architectures, databases are often hosted directly on virtual machines (EC2), where the user is responsible for installation, patching, backups, scaling, and availability. While this provides control, it also increases operational overhead.

Amazon RDS (Relational Database Service) simplifies database management by offering a fully managed PaaS solution. It handles backups, patching, monitoring, and availability, allowing developers to focus on application logic rather than infrastructure.

In this project, I demonstrate a practical migration of a MariaDB database hosted on an EC2 instance (Traditional DB) to Amazon RDS (MariaDB) using `mysqldump`.

---

## Project Objective

- Set up a traditional MariaDB database on an EC2 instance  
- Create and populate a sample database  
- Migrate the database from EC2 (IaaS) to Amazon RDS (PaaS)  
- Validate successful data migration  

---

## Architecture Overview

**Source:**
- EC2 Instance  
- MariaDB installed manually (Traditional Database — IaaS)  

**Target:**
- Amazon RDS (MariaDB — PaaS)  

**Migration Tool:**
- mysqldump  

**Flow:**

EC2 (MariaDB) ➝ Database Dump ➝ Amazon RDS (MariaDB)

![Myimage](./Images/Data_Migration_RDS.jpg)

---

## Step-by-Step Implementation

### Step 1: EC2 Instance Creation (Traditional Database Server)

- Launched an EC2 instance (Amazon Linux)  
- Configured the Security Group with required ports:  
  - 22 — SSH access  
  - 3306 — MySQL/MariaDB  
  - 80 — HTTP (optional, for future use)  

After instance creation, connected via SSH.

![Myimage](./Images/traditonl_hist.png)

---

### Step 2: Change Hostname for Identification

To clearly identify this server as a traditional database server:

sudo hostnamectl hostname Traditional-DB


This helps distinguish roles when working with multiple servers.


---

### Step 3: Install and Start MariaDB

Installed MariaDB on the EC2 instance:



sudo yum install mariadb105-server -y


Started and enabled the service:



sudo systemctl start mariadb
sudo systemctl enable mariadb


---

### Step 4: Login to MariaDB and Create Database

Logged in to MariaDB as root:



sudo mysql -u root -p

Created a sample database:

CREATE DATABASE myntra;

Switched to the database:



USE myntra;


![Myimage](./Images/Traditionl%20insert.png)

---

### Step 5: Create Table and Insert Data

Created a sample table:



CREATE TABLE user (<br>
id INT,<br>
name VARCHAR(10),<br>
city VARCHAR(10),<br>
age INT<br>
);


Inserted sample data:



INSERT INTO user VALUES (1, 'rohan', 'pune', 23);<br>
INSERT INTO user VALUES (2, 'Pratik', 'Mumbai', 22);<br>
INSERT INTO user VALUES (3, 'Rakesh', 'Ahilyanagar', 20);<br>
INSERT INTO user VALUES (4, 'onkar', 'Ahilyanagar', 26);<br>


Verified the data:



SELECT * FROM user;


At this point, the traditional database is fully ready.
---

### Step 6: Create Amazon RDS (MariaDB)

- Created an Amazon RDS instance  
- Engine: MariaDB  
- Provided initial database name: Myntra  
- Configured security group to allow:  
  - Inbound MySQL (3306) from EC2 security group  

RDS acts as a managed database service (PaaS).

---

### Step 7: Take Backup Using mysqldump (From EC2)

From the EC2 instance, created a database backup:



sudo mysqldump -u root -p myntra > myntra_bkp.sql


This command exports:
- Database schema  
- Table structure  
- Data  

into a single SQL file.

---

### Step 8: Restore Data to Amazon RDS

Used the RDS endpoint to restore the backup:



sudo mysql -h < RDS-ENDPOINT > -u admin -p Myntra < myntra_bkp.sql


This command imports the entire database into Amazon RDS.
![Myimage](./Images/RDS_DB.png)


---

### Step 9: Verify Migration on RDS

Logged into the RDS database:



sudo mysql -h < RDS-ENDPOINT > -u admin -p


Checked available databases:



SHOW DATABASES;


Switched to database:



USE Myntra;


Verified table and data:



SHOW TABLES;
SELECT * FROM user;



![Myimage](./Images/RDS_1.png)
---

## Conclusion

This project demonstrates a real-world database migration from a traditional EC2-hosted MariaDB (IaaS) to Amazon RDS (PaaS). By using `mysqldump`, the migration process becomes simple, reliable, and efficient.

Such migrations are commonly used to improve scalability, availability, and reduce operational effort in production environments.
