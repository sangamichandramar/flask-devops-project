###Flask DevOps Deployment Project

Overview

This project demonstrates an end-to-end DevOps workflow for deploying a containerized Flask application using Docker, Jenkins, and Amazon Web Services (AWS). The application is developed using Flask, containerized with Docker, automated through Jenkins, stored in Amazon Elastic Container Registry (ECR), and deployed on Amazon Elastic Container Service (ECS) using the Fargate launch type.

The primary objective of this project is to gain hands-on experience with containerization, Continuous Integration/Continuous Deployment (CI/CD), cloud deployment, and modern DevOps practices.

---

###Project Architecture

Developer
     │
     ▼
GitHub Repository
     │
     ▼
Jenkins Pipeline
     │
     ▼
Docker Image Build
     │
     ▼
Amazon ECR
     │
     ▼
Amazon ECS (Fargate)
     │
     ▼
Flask Application

---

###Technology Stack

Programming Language

- Python

Framework

- Flask

###DevOps Tools

- Docker
- Jenkins
- Git
- GitHub

###AWS Services

- Amazon EC2
- Amazon ECR
- Amazon ECS (Fargate)
- AWS IAM
- Amazon VPC
- Security Groups

---

###Project Structure

flask-devops-project/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── Dockerfile.jenkins
├── Jenkinsfile
└── README.md

---

###Features

- Developed a Flask web application.
- Containerized the application using Docker.
- Configured Jenkins for Continuous Integration.
- Built Docker images automatically.
- Pushed Docker images to Amazon Elastic Container Registry (ECR).
- Deployed the application using Amazon ECS (Fargate).
- Configured networking and security using AWS Security Groups.
- Successfully hosted the application on AWS.

---

###DevOps Workflow

1. Developed the Flask application.
2. Managed source code using Git and GitHub.
3. Created a Dockerfile for application containerization.
4. Configured Jenkins to automate Docker image builds.
5. Built the Docker image.
6. Authenticated Docker with Amazon ECR.
7. Tagged and pushed the Docker image to Amazon ECR.
8. Created an Amazon ECS Cluster.
9. Created a Task Definition using the Docker image stored in ECR.
10. Created an ECS Service using the Fargate launch type.
11. Configured networking, security groups, and public IP assignment.
12. Successfully deployed the application and accessed it through a web browser.

---

###Running the Project Locally

Clone the Repository

git clone https://github.com/sangamichandramar/flask-devops-project.git

cd flask-devops-project

Build the Docker Image

docker build -t flask-devops-app .

Run the Docker Container

docker run -d -p 5000:5000 flask-devops-app

Access the Application

Open the following URL in your browser:

http://localhost:5000

---

###AWS Deployment

The application was deployed using the following AWS services:

- Amazon Elastic Container Registry (ECR)
- Amazon Elastic Container Service (ECS)
- AWS Fargate
- Amazon EC2
- AWS IAM
- Security Groups

---

###CI/CD Pipeline

GitHub
   │
   ▼
Jenkins
   │
   ▼
Docker Build
   │
   ▼
Amazon ECR
   │
   ▼
Amazon ECS
   │
   ▼
Flask Application

---

###Key Concepts Implemented

- Docker Containerization
- Docker Image Management
- Jenkins Continuous Integration
- CI/CD Pipeline
- Amazon ECR
- Amazon ECS
- AWS IAM
- Docker Networking
- AWS Security Groups
- Cloud Deployment

---

###Learning Outcomes

This project helped in gaining practical knowledge of:

- Containerization using Docker
- Building and managing Docker images
- Jenkins automation
- Continuous Integration concepts
- Amazon ECR image management
- Amazon ECS deployment
- AWS networking fundamentals
- Security Groups configuration
- End-to-end DevOps workflow

---

###Future Enhancements

- Implement Continuous Deployment (CD)
- Integrate GitHub Webhooks
- Configure an Application Load Balancer (ALB)
- Enable HTTPS using AWS Certificate Manager (ACM)
- Add monitoring using Amazon CloudWatch
- Deploy infrastructure using Terraform
- Deploy applications on Amazon EKS (Kubernetes)

---

###Author

Sangami Chandrakumar

GitHub: https://github.com/sangamichandramar

---

###License

This project is intended for learning and educational purposes.

---

###Acknowledgement

This project was developed to gain practical experience with DevOps tools and AWS cloud services by implementing a complete containerized deployment pipeline from development to production.
