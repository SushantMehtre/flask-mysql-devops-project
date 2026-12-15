# Two-Tier Flask MySQL DevOps Project

## Project Overview

A two-tier Flask and MySQL application containerized using Docker and deployed on AWS EC2. The project demonstrates Linux administration, containerization, Docker networking, persistent storage, GitHub integration, Jenkins-based continuous integration and manual application deployment.

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Git and GitHub
- Docker
- Docker Compose
- Docker Hub
- Jenkins
- Python Flask
- MySQL
- Gunicorn

## Architecture

```text
Developer
    |
  GitHub
    |
  Jenkins
    |
Build and Test Docker Image
    |
Docker Hub (Image Registry)
    |
Manual Deployment
    |
  AWS EC2
    |
Docker Compose
    |
Flask Application ---- MySQL Database
    |                       |
 Port 5173             Docker Volume
    |
 End User
```

## Project Features

- Two-tier application architecture.
- Docker-based application containerization.
- Multi-container orchestration using Docker Compose.
- Dedicated Docker network for application and database communication.
- Persistent MySQL storage using Docker volumes.
- Jenkins Pipeline as Code using Jenkinsfile.
- Docker image building, import testing and version tagging.
- Docker Hub integration configured for image publishing.
- Environment-based database configuration.
- Manual deployment and application health verification.

## Repository Structure

```text
flask-mysql-devops-project/
├── Dockerfile
├── Jenkinsfile
├── docker-compose.yml
├── requirements.txt
├── .dockerignore
├── .gitignore
├── .env.example
└── README.md
```

## Deployment Workflow

1. Configure an Ubuntu AWS EC2 instance.
2. Install Docker and Docker Compose.
3. Obtain the original Flask application source.
4. Build the application Docker image.
5. Configure MySQL and environment variables.
6. Deploy the application using Docker Compose.
7. Configure Jenkins and GitHub credentials.
8. Execute the Jenkins CI pipeline.
9. Manually deploy the selected Docker image.
10. Verify application availability.

## Application Access

```text
http://<EC2-PUBLIC-IP>:5173
```

## Security Practices

- Sensitive environment variables are excluded from GitHub.
- Authentication tokens are managed through Jenkins Credentials.
- MySQL is accessible internally through Docker networking.
- AWS Security Groups restrict network access.
- Database data is maintained using persistent Docker volumes.

## Current Limitations

- Automated deployment through Jenkins is not implemented because the Jenkins service account cannot access the protected deployment directory.
- Deployment is performed manually.
- Registry publishing and CI pipeline success require final verification.
- HTTPS and production-grade monitoring are outside the current project scope.

## Future Improvements

- Automated continuous deployment.
- Automated rollback.
- Comprehensive application testing.
- HTTPS using Nginx.
- Prometheus and Grafana monitoring.

## Architecture Diagram

```mermaid
flowchart TD
    A[Developer] --> B[GitHub]
    B --> C[Jenkins]
    C --> D[Docker Build]
    D --> E[Image Testing]
    E --> F[Docker Hub]
    F -. Manual Deployment .-> G[Docker Compose on AWS EC2]
    G --> H[Flask Application]
    G --> I[MySQL Database]
    H <--> I
    I --> J[Docker Volume]
    K[User] -->|Port 5173| H
```

## Original Application Source

https://github.com/shim369/Flask-MySQL-Todo-App

The original application belongs to its respective author. This repository focuses on independently created DevOps configurations and deployment workflows.

## Author

Sushant Mehtre

DevOps and Cloud Engineering Enthusiast
