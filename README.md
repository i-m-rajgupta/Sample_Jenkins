
# Jenkins + Ansible Remote Server Deployment

## Project Overview

This project demonstrates automated remote server deployment
using Jenkins and Ansible.

Jenkins is responsible for executing the CI/CD pipeline,
while Ansible handles configuration management and application
deployment on remote Linux servers.

## Architecture

Developer
   |
   v
Git Repository
   |
   v
Jenkins Pipeline
   |
   v
Ansible Playbook
   |
   v
SSH Connection
   |
   v
Remote Linux Server
   |
   v
Application Updated

## Technologies Used

- Jenkins
- Ansible
- Linux / Ubuntu
- SSH
- Git / GitHub
- YAML
- HTML / CSS

## Project Structure

Sample-jenkins/
|
|-- index.html
|-- README.md

## Prerequisites

1. Jenkins installed and running.
2. Ansible installed on Jenkins agent.
3. Remote Linux server accessible through SSH.
4. SSH credentials configured in Jenkins.
5. Git repository configured in Jenkins.

In Jenkins:

1. Open Manage Jenkins.
2. Go to Credentials.
3. Add SSH private key credentials.
4. Configure the credential ID:
   remote-server-ssh

Execute Deployment

Click Build Now in Jenkins.

Jenkins will:

1. Checkout the latest source code.
2. Verify Ansible availability.
3. Connect to the remote server.
4. Execute the Ansible playbook.
5. Update application files.
6. Display deployment status.


## Author

DevOps Automation Project

Technologies: Jenkins | Ansible | Linux | Git
