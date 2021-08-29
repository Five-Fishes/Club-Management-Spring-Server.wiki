## Introduction
This is a guideline for Google Cloud Project(GCP) environment setup and deployment process
- Spring Boot Java Application
- Maven Wrapper
- Run the application using Docker container
- Source code for deployment is ready in Git Repository
- Using Single Google Compute Engine(GCE) instance
- Process is done manually via GCE SSH

## Google Cloud Project
If you don't have a GCP project yet, create one first

Can refer [here](https://cloud.google.com/resource-manager/docs/creating-managing-projects#creating_a_project)

## Google Compute Engine Creation
1. Go to your GCP project
2. In the sidebar, look for **Compute Engine -> VM instance**
3. Click on **Create Instance**
4. Enter Instance Configuration Information, there are default value defined
  - Name of the instance: `spring-server-1`
  - Region and Zone: `us-central1-a`
  - Machine Type: `e2-medium`
  - Boot Disk: `Debian GNU/Linux 10`
  - Identity and API access: `Compute Engine default service account:Allow default access`
  - Firewall: `Allow HTTPS traffic`
  - Labels: `project:cc-club-management`
5. After complete the Configuration, Click on **Create**

[More Reference](https://cloud.google.com/compute/docs/instances/create-start-instance#console)

## Setup Google Compute Engine Environment
### Set Firewall Rule
In default, the instance is exposed with port 443 only. The Java application will be running in port 8080 so we need to have a Firewall Rule to expose port 8080 for external call
1. In the sidebar, look up **VPC Network -> Firewall**
2. Click on Create Firewall Rule
3. Enter the Configuration Information of the Firewall Rule
  - Name: `allow-port-8080`
  - Targets: `Specified target tags`
  - Target tags: `https-server` (Any **Network Tags** of your instance is fine)
  - Source IP Ranges: `0.0.0.0/0` (For all IP or any IP range)
  - Protocols and Ports: `tcp:8080`
4. Click on **Create** after filling in all Configuration
5. Created Firewall Rule should be applied to your instance

### Install Dependencies
Connect to SSH of GCE instance created from GCP console
1. Install Git
```
sudo apt-get update
sudo apt-get install git
git --version
```
2. Install Java
```
sudo apt-get update
sudo apt-get install -yq openjdk-11-jdk
java --version
```
3. Setup Docker Repository
```
sudo apt-get update
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Docker’s official GPG key 
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Setup stable repository
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
4. Install Docker Engine
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
docker --version
```
5. Install Docker Compose
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
docker-compose --version
```

Reference
- [Install for Docker](https://docs.docker.com/engine/install/debian/)
- [Install for Java](https://cloud.google.com/java/getting-started/getting-started-on-compute-engine#use_a_startup_script_to_initialize_an_instance)

## Running Application
Connect to SSH of GCE instance created from GCP console

_you might need to add `sudo` in front of the command if you hit permission denied error_
1. Create a new Directory and change directory to it
```
# you may use any name for your directory
mkdir project
cd project
```
2. Clone Git project and change directory to it
```
git clone {git-project-repository-url}
cd {project-name}
```
3. Build the Docker Image with Maven Wrapper
```
./mvnw -Pprod verify -Dskiptests jib:dockerBuild

# Check Docker Images created
docker images
```
4. Run the Application with Docker Compose
```
docker-compose -f src/main/docker/app.yml up -d

# Check Docker Container running
docker ps
```

## Make Request Call
After the application running, you can make an HTTP request to your server via the External IP of the GCE instance
```
http://{external-ip}:8080/management/health
```