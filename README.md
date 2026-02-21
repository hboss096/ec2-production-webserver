# EC2 Production-Ready Web Server

## 📌 Project Overview
Deployed and configured an Apache web server on Amazon EC2 (Amazon Linux 2023).
Implemented service auto-restart, monitoring, logging, and CPU alarm.

---

## 🏗 Architecture
- Amazon EC2 (t2.micro)
- Apache (httpd)
- Security Group (SSH + HTTP)
- CloudWatch Agent
- CloudWatch Alarm (CPU > 70%)

---

## ⚙️ Implementation Steps

### 1️⃣ EC2 Deployment
- Created key pair
- Created security group
- Launched EC2 instance
- Installed Apache

### 2️⃣ Service Configuration
- Enabled Apache auto-start
- Configured auto-restart using systemd override

### 3️⃣ Monitoring
- Installed CloudWatch Agent
- Configured CPU metrics collection
- Created CloudWatch alarm

### 4️⃣ Incident Simulation
- Installed stress tool
- Simulated CPU spike
- Verified alarm trigger

---

## 🔍 Logs
- Access Log: `/var/log/httpd/access_log`
- Error Log: `/var/log/httpd/error_log`

---

## 🧠 Lessons Learned
- Importance of monitoring
- Service resilience configuration
- Security group best practices
- Basic production hardening

---

## 🚀 Future Improvements
- Add Application Load Balancer
- Add Auto Scaling Group
- Convert to Terraform (IaC)
- Add CI/CD pipeline

