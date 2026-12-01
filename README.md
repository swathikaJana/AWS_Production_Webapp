# 🚀 AWS Production-Style Web Application

A hands-on AWS cloud engineering project focused on deploying, securing, and scaling a web application using core AWS services.

This project uses my personal profile website as the application and progressively builds a production-style AWS infrastructure, covering compute, networking, storage, load balancing, auto scaling, and high availability.

> **Project status:** In Progress 🚧 . ** 8 of 8 phases completed**

## 🎯 Project Objectives

- Deploy a web application on Amazon EC2.
- Build a custom and secure Amazon VPC.
- Understand public and private subnet architecture.
- Configure Internet Gateway, NAT Gateway, and route tables.
- Host static website content using Amazon S3.
- Configure an Application Load Balancer.
- Implement Auto Scaling across multiple Availability Zones.
- Test application availability and instance recovery.

## 🏗️ Planned AWS Architecture

The target architecture will use a custom VPC distributed across two Availability Zones.

![AWS Architecture](architecture.svg)

*Build note: this build uses a single NAT Gateway in public-subnet-a to control cost. A production design would use one per AZ, as the diagram shows.*
*Note: This is the planned target architecture. The diagram will be updated as AWS resources are implemented and verified.*

## ☁️ AWS Services

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the personal profile web application |
| Amazon VPC | Provides isolated network infrastructure |
| Public Subnets | Host internet-facing resources such as the ALB |
| Private Subnets | Host application EC2 instances |
| Internet Gateway | Enables internet connectivity |
| NAT Gateway | Provides outbound-only internet access for private instances (single NAT in this build for cost control) |
| Security Groups | Control network traffic |
| Amazon S3 | Stores static website files and assets |
| Application Load Balancer | Distributes incoming application traffic |
| Auto Scaling Group | Maintains EC2 instance capacity across AZs |

## 🛠️ Technology Stack

- **Cloud Platform:** Amazon Web Services (AWS)
- **Application:** HTML, CSS
- **Web Server:** Apache HTTP Server
- **Version Control:** Git and GitHub
- **Operating System:** Amazon Linux 2023
- **Networking:** VPC, Subnets, Route Tables, Internet Gateway, NAT Gateway
- **Availability:** Application Load Balancer and Auto Scaling

## 📌 Implementation Roadmap

| Phase | Implementation | Status |
|---|---|---|
| 1 | Personal Profile Website + GitHub | ✅ Completed |
| 2 | First EC2 Deployment | ✅ Completed|
| 3 | Custom VPC + Public/Private Subnets | ✅ Completed |
| 4 | Internet Gateway, NAT Gateway + Route Tables | ✅ Completed |
| 5 | Security Groups | 🚧 Configured (traffic test in Phase 7) |
| 6 | S3 Static Website Hosting |  ✅ Completed |
| 7 | ALB + Auto Scaling across Two AZs | ✅ Completed |
| 8 | Failure Simulation + Recovery Testing | ✅ Completed |

## 🧪 Testing and Validation

The project will include practical validation of each AWS component:

- **EC2:** Verify that the personal profile website loads successfully.
- **VPC:** Validate subnet configuration and network routing.
- **Security Groups:** Verify permitted and restricted traffic.
- **S3:** Confirm that the static website is accessible through its configured endpoint.
- **ALB:** Verify traffic distribution to healthy EC2 targets.
- **Auto Scaling:** Terminate an instance and verify automatic replacement.
- **High Availability:** Verify application access when an individual application instance becomes unhealthy.

## 📂 Repository Structure

```text
AWS_Production_Webapp/
│
├── application/
│   ├── index.html
│   └── styles.css
│
├── screenshots/
│   ├── phase1-github-repo.png
│   ├── phase1-local-page.png
│   ├── phase2-*.png
│   └── phase3-*.png
│   └── phase4-*.png
│   ├── phase5-*.png
│   └── phase6-*.png
│
├── architecture.svg
├── .gitignore
└── README.md
```

## 📸 Project Evidence

### Phase 1: Personal Profile Website + GitHub ✅
![GitHub repository](screenshots/phase1-github-repo.png)
![Local webpage](screenshots/phase1-local-page.png)

- Built a responsive profile site with HTML and CSS
- Version-controlled with Git and published to GitHub
- Verified the page renders correctly locally before deployment

### Phase 2: First EC2 Deployment ✅

**EC2 instance running**
![EC2 instance](screenshots/phase2-ec2-instance.png)

**Security group inbound rules**
![Security group](screenshots/phase2-security-group.png)

**Apache running on the server**
![Apache status](screenshots/phase2-apache-status.png)

**Page served locally (`curl -I localhost`)**
![curl localhost](screenshots/phase2-curl-localhost.png)

**Page loaded in a browser from the internet**
![EC2 webpage](screenshots/phase2-browser-ec2.png)


- **AMI:** Amazon Linux 2023
- **Instance type:** t3.micro
- **Web server:** Apache (`httpd`) installed with `dnf`
- **Security group:** SSH (22) from my IP only, HTTP (80) from anywhere
- **Verification:** `curl localhost` returned the HTML, and the page loaded in a browser at the instance's public IPv4 address
<details>
<summary><b>Deployment commands (Phase 2)</b></summary>

```bash
# Update installed packages
sudo dnf update -y

# Install Apache web server and Git
sudo dnf install -y httpd git

# Start Apache now and on every reboot
sudo systemctl enable --now httpd

# Pull the application code from GitHub
git clone https://github.com/swathikaJana/AWS_Production_Webapp.git

# Publish the site to Apache's web root
sudo cp AWS_Production_Webapp/application/* /var/www/html/
```

</details>

### Phase 3: Custom VPC + Public/Private Subnets ✅

**VPC**
![VPC](screenshots/phase3-vpc.png)

**Subnets across two Availability Zones**
![Subnets](screenshots/phase3-subnets.png)

**Public vs private subnet settings**

| Public subnet | Private subnet |
|---|---|
| ![Public subnet settings](screenshots/phase3-public-subnet-settings.png) | ![Private subnet settings](screenshots/phase3-private-subnet-settings.png) |
- **Note:** the public subnets became internet-routable in Phase 4, once the Internet Gateway and route tables were added.
  
| Resource | Name | CIDR | Availability Zone |
|---|---|---|---|
| VPC | Swathi-Production-VPC | 10.0.0.0/16 | us-east-1 (region) |
| Public subnet | public-subnet-a | 10.0.1.0/24 | us-east-1a |
| Public subnet | public-subnet-b | 10.0.2.0/24 | us-east-1b |
| Private subnet | private-subnet-a | 10.0.3.0/24 | us-east-1a |
| Private subnet | private-subnet-b | 10.0.4.0/24 | us-east-1b |

- Created the VPC manually with a custom CIDR and enabled DNS hostnames
- Placed one public and one private subnet in each of two AZs
- Enabled auto-assign public IPv4 on the public subnets only
- **Verification:** all four subnets show Available, belong to the custom VPC, have non-overlapping CIDRs, and are split across `us-east-1a` and `us-east-1b`

### Phase 4: Internet Gateway, NAT Gateway + Route Tables ✅

**Internet Gateway attached to the VPC**
![Internet Gateway](screenshots/phase4-igw.png)

**Public route table**

| Routes | Subnet associations |
|---|---|
| ![Public RT routes](screenshots/phase4-public-rt-routes.png) | ![Public RT associations](screenshots/phase4-public-rt-associations.png) |

**NAT Gateway**
![NAT Gateway](screenshots/phase4-nat-gateway.png)

**Private route table**

| Routes | Subnet associations |
|---|---|
| ![Private RT routes](screenshots/phase4-private-rt-routes.png) | ![Private RT associations](screenshots/phase4-private-rt-associations.png) |

**Outbound connectivity test from a private subnet**

| Test output |
|---|
| ![Outbound test](screenshots/phase4-outbound-test.png) |

| Resource | Name | Configuration |
|---|---|---|
| Internet Gateway | AWS-Production-Webapp-IGW | Attached to Swathi-Production-VPC |
| Public route table | AWS-Production-Webapp-Public-RT | `10.0.0.0/16 → local`, `0.0.0.0/0 → IGW`; associated with both public subnets |
| NAT Gateway | AWS-Production-Webapp-NAT-A | Public NAT in public-subnet-a, with an Elastic IP |
| Private route table | AWS-Production-Webapp-Private-RT | `10.0.0.0/16 → local`, `0.0.0.0/0 → NAT`; associated with both private subnets |

- Used dedicated route tables instead of editing the main route table
- Public subnets route to the Internet Gateway; private subnets route outbound only through the NAT Gateway
- **Cost decision:** one NAT Gateway for this build. A production design would use one per AZ, because a single NAT is a single point of failure.
- **Verification:** launched a test instance in a private subnet with no public IP and connected through Session Manager. `curl https://checkip.amazonaws.com` returned the NAT Gateway's Elastic IP, confirming outbound traffic leaves through the NAT while the instance stays unreachable from the internet.
- **Cleanup:** terminated the test instance, deleted the NAT Gateway and released the Elastic IP to avoid ongoing charges. The NAT will be recreated in Phase 7.

### Phase 5: Security Groups 🚧

| ALB security group | App security group |
|---|---|
| ![ALB SG](screenshots/phase5-alb-sg-inbound.png) | ![App SG](screenshots/phase5-app-sg-inbound.png) |

| Security group | Inbound rule | Source |
|---|---|---|
| AWS-Production-Webapp-ALB-SG | HTTP 80 | 0.0.0.0/0 (internet) |
| AWS-Production-Webapp-App-SG | HTTP 80 | ALB security group only |

- Chained the app security group to the ALB security group so instances accept traffic only from the load balancer
- No SSH rule on any group; instances are managed through Session Manager
- **Verification (Phase 7):** the ALB reached both private instances through the ALB-to-app security group chain, and the instances have no public IP, so they cannot be reached directly from the internet
- 
### Phase 6: S3 Static Website Hosting ✅

**Website loading from the S3 endpoint**
![S3 website](screenshots/phase6-s3-browser.png)

| Files in the bucket | Static website hosting |
|---|---|
| ![S3 objects](screenshots/phase6-s3-objects.png) | ![S3 hosting](screenshots/phase6-s3-website-hosting.png) |

**Bucket policy (read-only public access)**
![Bucket policy](screenshots/phase6-s3-bucket-policy.png)

| Setting | Value |
|---|---|
| Bucket | swathi-production-webapp-site-2205 |
| Region | us-east-1 |
| Index document | index.html |
| Files | index.html, styles.css |
| Public access | Block Public Access disabled for this bucket only |
| Bucket policy | `s3:GetObject` allowed for everyone, read-only |

- Created an S3 bucket and enabled static website hosting with `index.html` as the index document
- Uploaded the same `application/` files that run on EC2
- Disabled Block Public Access on this bucket only, and added a read-only bucket policy, so visitors can read files but can't upload or delete
- **Verification:** the S3 website endpoint loads the profile page with its styling
- **Limitation:** S3 website endpoints serve HTTP only. HTTPS would need CloudFront, which is outside this project's scope.
- **Design note:** S3 hosts static content cheaply with no servers to manage. The EC2 and Auto Scaling setup in the next phase is the better fit for dynamic content, so the two show different hosting patterns.

Live endpoint (temporary, removed after the project): http://swathi-production-webapp-site-2205.s3-website-us-east-1.amazonaws.com

### Phase 7: ALB + Auto Scaling across Two AZs ✅
**Build**

| Launch template | ALB (both public subnets) |
|---|---|
| ![Launch template](screenshots/phase7-launch-template.png) | ![ALB details](screenshots/phase7-alb-details.png) |

| NAT Gateway (public subnet) | Private route table |
|---|---|
| ![NAT Gateway](screenshots/phase7-new-nat-gateway.png) | ![Private RT](screenshots/phase7-private-rt-routes.png) |

**Auto Scaling group: one instance per AZ**
![ASG instances](screenshots/phase7-asg-instances.png)

**Verification**

| Targets healthy | Page served through the ALB |
|---|---|
| ![Targets healthy](screenshots/phase7-target-group-healthy.png) | ![ALB browser](screenshots/phase7-alb-browser.png) |

**Requests alternating between instances in both AZs**
![Instance IDs](screenshots/phase7-instance-ids.png)

| Resource | Name | Configuration |
|---|---|---|
| Launch template | AWS-Production-Webapp-LT | Amazon Linux 2023, t3.micro, app security group, SSM instance profile, user data installs Apache and deploys the site |
| Target group | AWS-Production-Webapp-TG | HTTP 80, health check on `/` |
| Load balancer | AWS-Production-Webapp-ALB | Internet-facing, both public subnets, ALB security group |
| Auto Scaling group | AWS-Production-Webapp-ASG | Both private subnets, min 2 / desired 2 / max 4, ELB health checks on |

- Instances are disposable: the user data script builds each one identically at first boot
- `/instance.html` shows the serving instance ID and AZ, which makes load balancing visible
- **Verification:** the ALB DNS name loads the profile page, both targets show healthy, and repeated requests return different instance IDs in `us-east-1a` and `us-east-1b`

**Incident during the build**

![NAT in the wrong subnet](screenshots/phase7-nat-gateway.png)

- **Symptom:** the ALB returned 502 and every target was unhealthy
- **Diagnosis:** the instances' cloud-init logs showed `dnf` and SSM timeouts on outbound connections. The private route table was correct, which pointed at the NAT Gateway itself.
- **Root cause:** the NAT Gateway had been created in a private subnet (shown above). A NAT must sit in a public subnet so it can reach the internet through the Internet Gateway.
- **Fix:** recreated the NAT Gateway in a public subnet, repointed the private route table, and replaced the instances
- **Lesson:** user data runs only at first boot, so instances that fail setup must be replaced, not just reconfigured

### Phase 8: Failure Simulation + Recovery Testing ✅

| Test 1: loop during termination | Test 1: Auto Scaling activity |
|---|---|
| ![Loop](screenshots/phase8-test1-loop.png) | ![Activity](screenshots/phase8-test1-asg-activity.png) |

| Test 2: ELB health check failure |
|---|
| ![Test 2 activity](screenshots/phase8-test2-asg-activity.png) |

| Test | Action | Result |
|---|---|---|
| 1. Instance termination | Terminated the `us-east-1a` instance while polling the ALB every second | Four requests returned 502 over a few seconds, then every request was served by the `us-east-1b` instance. The ASG detected the termination and requested a replacement 2 seconds later. |
| 2. Unhealthy target | Stopped Apache on the `us-east-1b` instance (it kept running) | The ALB stopped routing to it. The ASG took it out of service after an **ELB system health check failure** and requested a replacement 2 seconds later. |
| 3. Instance stop in the other AZ | Stopped the `us-east-1b` instance | The ASG detected the stopped instance through its EC2 health check, took it out of service and launched a replacement |

- Tests 1 and 3 failed the instances at the EC2 level, so the ASG's normal health check caught them. Test 2 left the instance running, so only the **ELB health check** enabled on the ASG could detect it. Without that setting, the ASG would have left the instance in place.
- With one instance per AZ, losing either instance left the other AZ serving traffic
- Connection draining kept the old targets in "terminating" for about 5 minutes (the 300-second deregistration delay) without affecting users
- Replacement instances took about **X minutes** to become healthy (**fill in** from your timings)
- **Finding:** failover is fast but not instantaneous, because requests that reach a dead target return 502 until it is deregistered. Shorter health-check intervals would shrink that window.

## 💡 Key Learning Outcomes

By completing this project, I aim to demonstrate practical knowledge of:

- AWS infrastructure provisioning and configuration.
- Cloud networking and subnet design.
- Secure application deployment.
- Load balancing and horizontal scaling.
- Multi-AZ application architecture.
- Troubleshooting and recovery of cloud resources.

---

**Author:** Swathi  
**GitHub Repository:** [AWS_Production_Webapp](https://github.com/swathikaJana/AWS_Production_Webapp)

*Learning by building. Building by doing.*
