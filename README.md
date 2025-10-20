# EC2 Auto Scaling Demo on AWS

A hands-on AWS project demonstrating **auto scaling of EC2 instances based on CPU load**, integrated with **ELB and CloudWatch**.

---

## 🔹 Project Overview
This project simulates a **real-world scenario** where web traffic can fluctuate. EC2 instances automatically scale up or down to handle traffic efficiently.  

**Services Used:**
- EC2
- Auto Scaling Group (ASG)
- Elastic Load Balancer (ELB)
- CloudWatch

**Use Case:** Auto scale EC2 instances based on CPU load to maintain application performance.

---

## 🔹 Architecture Diagram
![Architecture Diagram](architecture-diagram.png)
*Illustrates EC2 instances behind ELB, monitored by CloudWatch, auto scaled by ASG.*

---

## 🔹 Features
- Automatic **launch/terminate of EC2 instances** based on CPU utilization  
- Load balanced traffic using **ELB**  
- CloudWatch monitoring for CPU metrics  
- Highly **scalable and fault-tolerant architecture**  

---

## 🔹 Step-by-Step Implementation

1. **Launch Base EC2 Instance**
   - Amazon Linux 2 AMI
   - Install Apache web server
   - Create a sample index.html page

2. **Create AMI** of the instance to use for Auto Scaling  

3. **Create Launch Template**
   - Specify AMI, instance type, security groups, and user data

4. **Create Auto Scaling Group (ASG)**
   - Attach Launch Template
   - Configure minimum, maximum, and desired capacity
   - Attach **ELB Target Group**

5. **Configure Scaling Policy**
   - Target Tracking Policy
   - Metric: Average CPU utilization
   - Threshold: 60%

6. **Test Auto Scaling**
   - Simulate CPU load using `stress` tool
   - Observe new instances launching automatically
   - Stop load to observe scaling down

---

## 🔹 How to Test
```bash
# Install stress tool
sudo yum install -y stress

# Generate CPU load for 5 minutes
stress --cpu 80 --timeout 300

```

Linkedin Link: https://www.linkedin.com/posts/md-faizan-bb9998234_aws-cloudcomputing-ec2-activity-7385985415113068544-DBuK?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo