<h1 align="center">Hey there! 👋 I'm Rajeev H P</h1>
<h3 align="center">AWS Cloud & DevOps Enthusiast | Aspiring DevOps Engineer | Karnataka, India</h3>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:2563EB&height=180&section=header&text=AWS%20%7C%20DevOps&fontSize=48&fontColor=ffffff" alt="AWS and DevOps banner" />
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/rajeev-hp"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin" alt="LinkedIn" /></a>
  <a href="mailto:rajeevomk91@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/rajeevh-p"><img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" alt="GitHub" /></a>
</p>
<p align="center"><img src="https://komarev.com/ghpvc/?username=rajeevh-p&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" /></p>

## 👨‍💻 About Me

I am a Civil Engineering graduate from Dr. Ambedkar Institute of Technology, Bangalore, transitioning into the IT industry with hands-on project experience in AWS cloud infrastructure, DevOps automation, CI/CD pipelines and containerized application deployment.

- 🔭 Working on AWS and DevOps projects to strengthen my practical skills.
- 🌱 Building my knowledge of Terraform, Kubernetes and Amazon EKS.
- ⚙️ Interested in automation, cloud infrastructure and high-availability architecture.
- 🎯 Seeking an entry-level DevOps Engineer or Cloud Engineer opportunity.
- 📫 Reach me at [rajeevomk91@gmail.com](mailto:rajeevomk91@gmail.com).

## 🛠️ DevOps Tools & Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,linux,windows,bash,python,git,github,jenkins,maven,docker,ansible,terraform,kubernetes,nginx&perline=7" alt="AWS, Linux, Windows, Bash, Python, Git, GitHub, Jenkins, Maven, Docker, Ansible, Terraform, Kubernetes and Nginx" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/SonarQube-Code%20Quality-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" alt="SonarQube" />
  <img src="https://img.shields.io/badge/Trivy-Security%20Scanning-1904DA?style=for-the-badge" alt="Trivy" />
  <img src="https://img.shields.io/badge/Nexus-Artifact%20Repository-1B1C30?style=for-the-badge" alt="Nexus" />
  <img src="https://img.shields.io/badge/Apache%20Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black" alt="Tomcat" />
</p>

| Category | Skills |
| --- | --- |
| Cloud platform | Amazon Web Services (AWS) |
| AWS services | IAM, EC2, VPC, S3, EBS, Auto Scaling, ALB, NLB, Route 53, CloudWatch, cloud security fundamentals |
| Operating systems | Linux, Windows |
| Scripting | Python, Bash shell scripting |
| Source code management | Git, GitHub |
| CI/CD | Jenkins, declarative pipelines, multibranch pipelines, webhooks |
| Build and artifact management | Maven, Nexus Repository |
| Code quality and security | SonarQube, Trivy |
| Containerization | Docker, Docker Compose, Docker Hub |
| Container orchestration | Kubernetes, Amazon EKS (foundational) |
| Configuration management | Ansible |
| Infrastructure as Code | Terraform (foundational) |
| Web and application servers | Nginx, Apache Tomcat |
| Methodologies | SDLC, Agile, DevOps |

## 🔄 DevOps Tool Overview

| Tool | Purpose |
| --- | --- |
| AWS | Cloud infrastructure, networking, storage and application hosting. |
| Linux / Windows | Operating environments for applications and tools. |
| Python / Bash | Scripting and automation of repetitive tasks. |
| Git / GitHub | Version control and source code collaboration. |
| Jenkins | Automation of continuous integration and delivery pipelines. |
| Maven | Compilation, testing and packaging of Java applications. |
| SonarQube | Static code analysis and quality checks. |
| Trivy | Container image vulnerability scanning. |
| Nexus Repository | Storage and management of build artifacts. |
| Docker / Docker Compose | Application packaging and multi-container environments. |
| Docker Hub | Container image storage and distribution. |
| Ansible | Configuration management using inventories, modules and playbooks. |
| Terraform | Infrastructure provisioning through declarative configuration. |
| Kubernetes / Amazon EKS | Container orchestration and managed Kubernetes on AWS. |
| Nginx / Apache Tomcat | Web serving and Java application hosting. |
| CloudWatch | AWS monitoring, metrics and logs. |

## 🚀 Personal DevOps Projects

### 1. Automated 2-Tier Web Application Deployment on AWS Custom VPC

**Description:** Designed and deployed AWS infrastructure with a custom VPC, public and private subnets, Internet Gateway and NAT Gateway. Hosted a containerized web application on EC2 instances behind an Application Load Balancer (ALB).

**Technologies:** AWS VPC, EC2, public/private subnets, Internet Gateway, NAT Gateway, ALB, Docker.

**Infrastructure overview:**

```mermaid
flowchart TD
    U[Users] --> ALB[Application Load Balancer]
    subgraph VPC[Custom AWS VPC]
        ALB --> EC2[EC2 instances]
        EC2 --> APP[Containerized web application]
        NET[Public and private subnets]
        IGW[Internet Gateway]
        NAT[NAT Gateway]
    end
```

*Conceptual overview of the components described in my project; not a complete network or database topology.*

### 2. End-to-End Automated CI/CD Pipeline with Security Scanning and Containerized Deployment

**Description:** Built a webhook-triggered Jenkins declarative pipeline to automate Git checkout, Maven build and unit testing, SonarQube quality checks and Nexus artifact management. Integrated Trivy container image vulnerability scanning before deploying a containerized Java application using Docker and Apache Tomcat.

**Technologies:** Git, GitHub, Jenkins, Maven, SonarQube, Nexus Repository, Docker, Trivy, Apache Tomcat.

**Pipeline workflow:**

```mermaid
flowchart TD
    A[GitHub webhook] --> B[Jenkins pipeline]
    B --> C[Git checkout]
    C --> D[Maven build and unit tests]
    D --> E[SonarQube quality checks]
    E --> F[Nexus artifact management]
    F --> G[Docker image build]
    G --> H[Trivy vulnerability scan]
    H --> I[Containerized application deployment]
```

### 3. Jenkins Multibranch CI/CD Pipeline – 10 Microservices E-commerce Application on AWS EKS

**Description:** Project focused on deploying a 10-microservices e-commerce application to Amazon EKS using a Jenkins multibranch CI/CD pipeline.

**Technologies:** Jenkins, AWS EKS, Kubernetes.

**Project focus:** Branch-based pipeline automation and microservices deployment on managed Kubernetes infrastructure.

### 4. Configuration Management using Ansible

**Description:** Performed configuration management on multiple AWS servers using Ansible modules and playbooks.

**Tasks performed:**

- Software installation on managed servers.
- Copying files across servers.
- Creating user accounts.
- Automating configuration tasks with Ansible playbooks.

**Technologies:** AWS, Ansible, YAML playbooks.

## 📜 Certifications & Technical Training

### AWS certifications listed in my CV

- AWS Certified Cloud Practitioner — Hope Foundations, Bangalore (training period: September 2023 – December 2023).
- AWS Certified AI Practitioner — Self-study preparation.

### AWS and DevOps Training

**Besant Technologies, Rajaji Nagar, Bangalore | April 2026 – Present**

- Hands-on AWS infrastructure and application deployment using CI/CD.
- Jenkins pipeline automation, Dockerfile creation and Docker image builds.
- Multi-container application environments using Docker Compose and image management using Docker Hub.
- Ansible configuration management and foundational Terraform and AWS EKS knowledge.
- Understanding of Agile, SDLC and DevOps methodologies.

## 🎓 Education

| Qualification | Institution | Duration | Result |
| --- | --- | --- | --- |
| Bachelor of Engineering – Civil Engineering | Dr. Ambedkar Institute of Technology, Bangalore | 2019–2023 | 7.63/10 CGPA |
| Pre-University – Biology | Vidyavahini PU College, SIT Extension, Tumkur | 2017–2019 | 82.16% |

## 💡 Core Competencies

Cloud infrastructure • CI/CD automation • Source code management • Containerization • Configuration management • Scripting • Cloud security fundamentals • High-availability architecture concepts • Critical thinking • Continuous learning

## 📊 GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=rajeevh-p&amp;show_icons=true&amp;theme=github_dark" alt="Rajeev's GitHub statistics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rajeevh-p&amp;layout=compact&amp;theme=github_dark" alt="Rajeev's most used languages" />
</p>

## 🤝 Connect with Me

- **LinkedIn:** [Rajeev H P](https://www.linkedin.com/in/rajeev-hp)
- **GitHub:** [rajeevh-p](https://github.com/rajeevh-p)
- **Email:** [rajeevomk91@gmail.com](mailto:rajeevomk91@gmail.com)

<p align="center"><b>Thank you for visiting my GitHub profile!</b></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:2563EB&height=100&section=footer" alt="Footer" /></p>
