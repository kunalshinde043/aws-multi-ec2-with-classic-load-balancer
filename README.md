
# Classic Load Balancer with 3 Amazon Linux Instances  
*"Balancing Traffic Across Multiple EC2 Instances previous generations Classic load Balancer"*  

---

## Overview  
This project demonstrates how to deploy **three Amazon Linux EC2 instances** behind a **Classic Load Balancer (CLB)** on AWS. Each instance runs Apache with a custom HTML page. The CLB distributes incoming traffic evenly across all three instances, ensuring high availability and scalability.

---

## Architecture Overview  

Below is the high-level architecture of this project:

![Architecture Diagram Placeholder](Classic_load_balancer.drawio.png)

---

## Prerequisites  

- AWS Account with permissions to create EC2 instances and Load Balancers  
- Security group allowing:  
  - **Port 22 (SSH)** for instance access  
  - **Port 80 (HTTP)** for web access  
- Basic knowledge of Linux commands  
- Key pair (.pem) file for SSH login  

---

## Steps Followed  

### 1. Launch Three EC2 Instances  

- Launch **3 Amazon Linux EC2 instances**.  
- Choose **Amazon Linux 2 AMI** (or Amazon Linux 2023 Kernel).  
- Attach the same **security group** that allows HTTP and SSH traffic.  
![alt text](image.png)

---

### 2. Add User Data Script  

Use the following **User Data Script** while launching each instance. It installs Apache, starts the service, and creates a custom HTML page:

```bash
#!/bin/bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html
````

*(Use the same script for all 3 instances to ensure consistency.)*
![alt text](image-1.png)

---

### 3. Verify Instances

After launch, check that Apache is running on each instance by accessing its **Public IP** in the browser:

```
http://<instance-public-ip>
```


---

### 4. Create a Classic Load Balancer

* Navigate to **EC2 Console → Load Balancers → Create Load Balancer**.
![alt text](image-8.png)
* Select **Classic Load Balancer**.
![alt text](image-2.png)
* Give it a name (e.g., `Classic-load-balancer`).
* Use the **same security group** used for the EC2 instances.
* Configure listener on **Port 80 HTTP**.



---

### 5. Add Instances to the Classic Load Balancer

* In the **Instances** step, select all three EC2 instances created earlier.
* Ensure health checks are properly configured (HTTP on port 80).


---

### 6. Review and Create

* Verify the **Summary** screen — it should list all three instances attached.
![alt text](image-4.png)
* Click **Create** to launch the Load Balancer.



---

### 7. Test the Classic Load Balancer

* Copy the **DNS name of the Classic Load Balancer** from the AWS Console.
* Paste it into your browser.
* Refresh the page multiple times — you should see responses from all three instances (each hostname appearing alternately).

```
http://<classic-load-balancer-dns>
```

![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)


---

## Result

The Classic Load Balancer successfully distributes traffic across the three EC2 instances. By refreshing the browser, you will observe different hostnames, indicating load balancing is working.

---

## Tech Stack

* **OS**: Amazon Linux 2 / Amazon Linux 2023 Kernel
* **Web Server**: Apache (httpd)
* **Load Balancer**: AWS Classic Load Balancer
* **Hosting**: AWS EC2

---

## Summary

In this project, we launched **three Amazon Linux EC2 instances**, installed Apache via **User Data Scripts**, and configured a **Classic Load Balancer** to distribute traffic across them. This setup demonstrates basic load balancing and high availability on AWS.

---

## Contact

If you face any issues or have questions, feel free to reach out to me:

* **Email:** [kunalshinde066@gmail.com](mailto:kunalshinde066@gmail.com)
* **LinkedIn:** [https://www.linkedin.com/in/kunal-shinde-1b17a2205/](https://www.linkedin.com/in/kunal-shinde-1b17a2205/)

---


