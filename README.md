# CICD WAR Deployment Pipeline with Jenkins, Maven, Nexus, and Ansible

## Project Overview

This project demonstrates a complete CI/CD pipeline for building, storing, and deploying a Java WAR application using Jenkins, Maven, Nexus, and Ansible.

The pipeline includes:

* Checkout from GitHub
* Maven WAR build
* Upload WAR to Nexus repository
* Deployment to EC2 instances using Ansible

## Tech Stack

* **GitHub**: Source code repository
* **Jenkins**: CI/CD orchestration
* **Maven**: Java project build tool
* **Nexus Repository**: Artifact repository
* **Docker**: Jenkins and Nexus containers (optional)
* **Ansible**: Deployment automation
* **Amazon Linux 2023 EC2**: Target environment

## Directory Structure

```
CICD-mvn-nexus-project/
├── Jenkinsfile       # Pipeline script
├── pom.xml           # Maven project file
├── src/              # Java source code
├── ansible/          # Ansible playbooks and inventory
│   ├── deploy.yml
│   └── inventory
└── README.md
```

## Prerequisites

* Jenkins installed (can be Dockerized)
* Maven installed on Jenkins agent
* Nexus Repository (Docker container or installed on EC2)
* Ansible installed on Jenkins agent or deployment server
* GitHub repo containing the project
* Jenkins credentials:

  * `github-pat` → GitHub Personal Access Token
  * `nexus-credentials-id` → Nexus username/password

## Pipeline Stages

1. **Checkout SCM**

   * Jenkins clones the GitHub repo using PAT credentials.
2. **Build WAR**

   * Maven builds the WAR artifact from `pom.xml`.
3. **Upload to Nexus**

   * WAR file is uploaded to the configured Nexus Maven repository.
4. **Deploy via Ansible**

   * Ansible playbook deploys the WAR to target EC2 instances or containers.

## Jenkins Pipeline Configuration

* **Pipeline Definition:** Pipeline script from SCM
* **SCM:** Git
* **Repository URL:** `https://github.com/nikchand/CICD-mvn-nexus-project.git`
* **Branch:** `main`
* **Credentials:** `github-pat`
* Ensure the `Jenkinsfile` is at the root of the repo.

## How to Run

1. Push the latest code including `Jenkinsfile` to GitHub.
2. Configure Jenkins pipeline as above.
3. Click **Build Now** in Jenkins.
4. Monitor console output for:

   * Git checkout success
   * Maven WAR build
   * Nexus upload success
   * Ansible deployment success

## Notes

* Replace `<NEXUS_EC2_IP>` in the Jenkinsfile with your Nexus server IP.
* Ensure Maven, curl, and Ansible are installed on Jenkins agent.
* Do not hardcode credentials; use Jenkins credentials store.
* The pipeline is end-to-end: Git → Build → Nexus → Deploy.

## References

* [Jenkins Pipeline Documentation](https://www.jenkins.io/doc/book/pipeline/)
* [Maven Official Site](https://maven.apache.org/)
* [Sonatype Nexus Repository](https://www.sonatype.com/nexus-repository-oss)
* [Ansible Documentation](https://docs.ansible.com/)
