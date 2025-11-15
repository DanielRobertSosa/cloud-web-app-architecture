# ☁️ Cloud Web Application Architecture – Week 2 Project

This project designs a simple, production-style cloud architecture for a web application and explains the reasoning behind each choice.  
The focus is on **scalability**, **high availability**, **security**, and **cost-aware design** rather than on specific code.

---

## 🏗️ Architecture Diagram

<img width="1024" height="1536" alt="Cloud Archtect Design" src="https://github.com/user-attachments/assets/69db4041-67b7-45f2-9347-61d5eb6b47cd" />

---

## 🧩 Core Components & Their Purpose

### 1. Users / Clients (Browsers)
- End-users accessing the web application over HTTPS.
- Represent traffic coming from the public internet.

### 2. Cloud Region (e.g., `us-east-1`)
- Logical geographic area where all resources are deployed.
- Inside the region, resources are spread across **two Availability Zones (AZ A & AZ B)** for high availability.

### 3. Load Balancer (L7 / HTTP)
- Entry point into the application from the internet.
- Distributes incoming HTTP/HTTPS traffic across multiple web/app servers.
- Performs health checks and only sends traffic to healthy instances.
- Abstracts away individual server failures from the user.

### 4. Web / App Servers (Auto Scaling Group)
- Run the application code (frontend + backend/API).
- Deployed across **two Availability Zones** for resilience.
- Designed to be **stateless** so any instance can handle any request.
- Managed by an **Auto Scaling Group**:
  - Automatically adds instances when load increases.
  - Removes instances when traffic is low to reduce cost.

### 5. Relational Database (RDS-style)
- Stores structured application data (users, orders, transactions, etc.).
- Configured in a **Multi-AZ** setup:
  - Primary database in one AZ.
  - Standby replica in another AZ for automatic failover.
- Typically scaled **vertically** (bigger instance size, more storage) as load grows.

### 6. Object Storage (S3-style)
- Stores static assets and large objects:
  - Images, CSS, JS files
  - User uploads
  - Backups and logs
- Offloads file storage from web/app servers and database.
- Provides built-in durability and high availability across multiple AZs.

---

## 📈 Scaling & Design Decisions

### Horizontal vs Vertical Scaling

- **Web/App Tier – Horizontal Scaling**
  - Implemented using an Auto Scaling Group.
  - Scale **out** by adding more instances when traffic increases.
  - Scale **in** during low-traffic periods to save cost.
  - Works well because the app servers are stateless.

- **Database Tier – Vertical + HA**
  - Scaling done mainly by increasing instance size (CPU/RAM/storage).
  - Write traffic is often harder to scale horizontally for relational databases.
  - Multi-AZ configuration provides high availability rather than more write capacity.
  - Read replicas can be added later if read load becomes heavy.

- **Object Storage – Managed Scaling**
  - Automatically scales with the amount of data and requests.
  - No need to manage servers or capacity manually.

### Why Horizontal Scaling for App Servers?

- Traffic to the frontend can be very spiky.
- Easy to add more identical app instances behind a load balancer.
- Failure of a single server has little impact; others continue serving traffic.
- Better cost control: pay for extra capacity only when needed.

---

## 🔐 Security Measures

- **HTTPS only** from clients to the load balancer.
- **Network segmentation** (conceptually):
  - Public-facing load balancer.
  - Web/app servers and database placed in private subnets.
- **Security groups / firewall rules**:
  - Load balancer: allows inbound HTTP/HTTPS from the internet.
  - Web/app servers: only accept traffic from the load balancer.
  - Database: only accepts traffic from the app servers, never directly from the internet.
- **Least Privilege Access**:
  - App servers have only the permissions they need (e.g., to read/write specific buckets).
  - No direct database or S3 access from the public internet.

---

## 🧱 Redundancy & Fault Tolerance

- **Multi-AZ Deployment**:
  - App servers are spread across **AZ A and AZ B**.
  - If one AZ has an outage, the other AZ can still serve traffic.
- **Multi-AZ Database**:
  - Primary database in one AZ; standby in another.
  - Automatic failover reduces downtime during an AZ or instance failure.
- **Load Balancer**:
  - Routes traffic only to healthy instances.
  - Can continue to serve users even if individual servers fail.
- **Object Storage**:
  - Stores multiple copies of data across AZs to avoid data loss.

---

## ⚖️ Performance vs Cost Optimization

- **Auto Scaling for App Servers**:
  - Reduces cost by running fewer instances during low traffic.
  - Maintains performance by scaling out during peak usage.

- **Database Choices**:
  - Multi-AZ and larger instance sizes increase cost but dramatically improve reliability.
  - In a cost-conscious environment, you might start with:
    - Single AZ
    - Smaller instance size
    - No read replicas
  - As the application grows, you can scale up the DB and add replicas as needed.

- **Object Storage for Static Assets**:
  - Storing static files in object storage instead of on app servers:
    - Reduces load on the servers.
    - Can reduce instance size and cost.
    - Simplifies stateless design.

Overall, the design balances **high availability** with **cost awareness** by:
- Using horizontal scaling only where it makes sense (app tier).
- Using vertical scaling and Multi-AZ for the database.
- Leveraging managed storage that scales automatically.

---

## 🧠 Learning Outcomes

By completing this project, I practiced:

- Identifying the **core building blocks** of a cloud-hosted web application.
- Designing for **horizontal scaling**, **vertical scaling**, and **high availability**.
- Thinking through **security** (network isolation, least privilege).
- Considering **redundancy** and **fault tolerance** using multiple Availability Zones.
- Balancing **performance and resilience** against **cost** in cloud architecture decisions.

This architecture provides a strong foundation for future hands-on projects using AWS services such as ALB, EC2, Auto Scaling, RDS, S3, and VPC.
