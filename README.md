# 📷 Secure Photo Album Website on Oracle Cloud Infrastructure (OCI)

The **Photo Album Website** is a secure web application deployed on **Oracle Cloud Infrastructure (OCI)**.  
It allows users to view photo albums, with metadata stored in a **MySQL database** and images hosted on **OCI Object Storage**.    

---

## 📌 Features

- 🌐 **Cloud-Hosted Website**: PHP-based photo album accessible via Reserved Public IP.  
- 🛡️ **Secure Networking**: Virtual Cloud Network (VCN) with public/private subnets, NSGs, and security lists.  
- 🗄️ **Database Integration**: MySQL 8.0.33 for storing photo metadata with phpMyAdmin for management.  
- 📂 **Object Storage**: OCI Object Storage bucket for hosting photos with public access.  
- ⚙️ **Reliable Infrastructure**: Multi-subnet deployment ensuring redundancy and availability.  
- 🔒 **Cloud Security**: Principle of least privilege enforced with security lists and network rules.  

---

## 🌟 Project Overview

The project was built step by step, following a structured approach:  

### 🔹 Step 1: VCN and Subnet Design
- Created a **VCN (SRautVCN)** in the `us-ashburn-1` region.  
- Designed **public and private subnets** across two availability domains.  
- Configured routing: public subnets linked to Internet Gateway; private subnets linked to private route table.  

### 🔹 Step 2: Network Security Groups
- Configured **Test-InstanceNSG**: Allowed ICMP and general testing traffic.  
- Configured **Web-tierNSG**: Allowed HTTP, SSH, and ICMP traffic from specified sources, plus TCP from private subnet.  

### 🔹 Step 3: Compute Instances
- Launched **Web Server/Bastion Host** on Oracle Linux 8 with Apache + PHP.  
- Configured **Test Instance** for validation in a private subnet.  

### 🔹 Step 4: Reserved Public IP Allocation
- Assigned a **Reserved Public IP** to the web server for consistent accessibility.  

### 🔹 Step 5: MySQL Database Setup
- Provisioned **MySQL 8.0.33** database instance.  
- Configured database networking for secure access from the web server.  
- Created a **photosDB table** to store photo metadata.  

### 🔹 Step 6: Security Lists
- Configured **PublicSubnet2SL**: Allowed SSH and ICMP traffic as required.  
- Configured **PrivateSubnet1SL**: Restricted database access to only the web server and authorized sources.  

### 🔹 Step 7: phpMyAdmin Installation
- Installed **phpMyAdmin** on the web server for MySQL database management.  
- Verified connectivity and schema creation.  

### 🔹 Step 8: Object Storage Integration
- Created an **OCI Object Storage bucket** for hosting photos.  
- Configured bucket permissions for **public read-only access**.  
- Uploaded and served photos via the web application.  

### 🔹 Step 9: Website Deployment
- Updated `constants.php` with OCI resource configurations.  
- Verified **directory structure** and **permissions**.  

### 🔹 Step 10: Testing & Verification
- **Functional Testing**: Verified photo listing and metadata retrieval.  
- **Security Testing**: Conducted SSH tests and ICMP pings to validate security rules.  

---

## 🏗️ Architecture

<img width="845" height="703" alt="image" src="https://github.com/user-attachments/assets/1dc1569c-d08c-4143-b07b-ba8e4eb3fd3c" />


---

## 🛠️ Tech Stack

- **Cloud Platform**: Oracle Cloud Infrastructure (OCI)  
- **Compute**: OCI Compute Instances (Oracle Linux 8, Apache + PHP)  
- **Database**: MySQL 8.0.33 + phpMyAdmin  
- **Storage**: OCI Object Storage  
- **Networking & Security**: VCN, NSGs, Security Lists, Reserved Public IP  
- **Languages & Tools**: PHP, SQL, Apache, phpMyAdmin  

---

## 🔒 Security Best Practices

- Database hosted in a **private subnet** with strict security list rules.  
- **NSGs** applied to control web and test instance traffic.  
- **Reserved Public IP** ensures stable access without exposing internal resources.  
- Applied **least-privilege access** for all components.  

---

## 🚀 Future Enhancements

- 🔐 Add user authentication for photo uploads.  
- ⚡ Use **OCI Load Balancer** for high availability.  
- 🔒 Enable **HTTPS with SSL/TLS certificates**.  
- 📈 Integrate **OCI Monitoring and Logging** for better observability. 
