# Student Registration System (3-Tier Java Web App on AWS)







## Introduction

The Student Registration System is a Java web application (student.war) that lets users register students, view the list of registered students, and edit or delete records. The project is deployed on AWS using a 3-tier architecture:

• Frontend tier: Nginx web server (public subnet)
• Backend tier: Apache Tomcat application server running student.war (private subnet)
• Database tier: MariaDB on Amazon RDS (private subnet)

Keeping the backend and database in private subnets means they are not directly reachable from the internet, which makes the setup more secure.

## Architecture



<img width="1536" height="1024" alt="WhatsApp Image 2026-12-08 at 11 35 52" src="https://github.com/user-attachments/assets/687e813a-99e6-4c8e-9fc7-67b75db6e06e" />

    
      



## Skills Used

• Java (JSP / Servlets) and WAR packaging





• Apache Tomcat (application server)





• Nginx (web server and reverse proxy)





• MariaDB / MySQL






• AWS EC2, RDS, VPC, public and private subnets, security groups
• Linux (Amazon Linux 2023), SSH and server configuration

 ## Setup Steps

1. Database (Amazon RDS + DB management instance)

1. Create an RDS MariaDB instance in the private subnets.
2. Launch a third EC2 instance and install the MariaDB client.
3. Connect from that instance to RDS:
mysql -h <rds-endpoint> -P 3306 -u admin -p --ssl-verify-server-cert --ssl-ca=./global-bundle.pem


4. Create the database and table:
CREATE DATABASE studentapp;
USE studentapp;

### CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    student_name VARCHAR(100),
    student_addr VARCHAR(255),
    student_age INT,
    student_qual VARCHAR(100),
    student_percent INT,
    student_year_passed INT
);

2. App-Server (Tomcat on private subnet)

1. Launch an EC2 instance in the private subnet. Use the app (frontend) server as a jump host to reach it over SSH.
2. Install Java and Apache Tomcat.
3. Copy student.war to the Tomcat webapps folder.
4. Update the database connection settings (RDS endpoint, username, password, database name) in the Tomcat configuration (for example context.xml).
5. Add the MariaDB/MySQL JDBC driver (.jar) to Tomcat's lib folder.
6. Start Tomcat:
sudo systemctl start tomcat
sudo systemctl enable tomcat

3. Proxy-server (Nginx)

1. Launch an EC2 instance in the public subnet and install Nginx.
2. Configure Nginx to forward requests to the backend Tomcat server:
server {
    listen 80;

    location / {
        proxy_pass http://<backend-private-ip>:8080/student/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
3. Restart Nginx:
sudo nginx -t
sudo systemctl restart nginx

4. Security Groups

Allow inbound from
Frontend (Nginx)
Internet on port 80 / 443
Backend (Tomcat)
Frontend server on port 8080
Database (RDS)
Backend server and DB management server on port 3306

## Input





<img width="1600" height="899" alt="WhatsApp Image 2026-12-08 at 11 31 43 (1)" src="https://github.com/user-attachments/assets/d84c2666-55c8-427b-9cfa-83004f147717" />


The user enters student details in the Student Registration Form:

• Student Name
• Student Address
• Student Age
• Student Qualification
• Student Percentage
• Year Passed



### Student Registration Form

## Output



<img width="1600" height="899" alt="WhatsApp Image 2026-12-08 at 11 31 43" src="https://github.com/user-attachments/assets/d79d5c25-33f1-431a-8a5b-c084a508d999" />


After clicking Register, the student is saved and shown in the Students List page, which has Edit and Delete options for each record.



### Students List

Data Stored in Database


<img width="1600" height="900" alt="WhatsApp Image 2026-12-08 at 11 31 43 (2)" src="https://github.com/user-attachments/assets/47b81d0d-7888-4138-b50f-0cc35329290c" />



The submitted data is stored in the students table of the studentapp database on Amazon RDS (MariaDB). This can be verified from the DB management instance:






## Conclusion

This project demonstrates how to deploy a Java web application on AWS using a secure 3-tier architecture. Nginx serves as the public entry point, Tomcat runs the application in a private subnet, and the data is stored reliably in a managed MariaDB database on Amazon RDS. The Input, Output and Database screenshots confirm that the full flow works end to end: registration form, backend processing and data storage.



## Auther 
### Darshan Patil  
