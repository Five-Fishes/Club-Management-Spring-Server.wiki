# Guide to Setup Repository
Here is a guide to help you setup the repo in local machine

## Dependency
* Java
* Apache Maven
* MYSQL Workbench
* Docker

## IDE
Intellij is recommended<br>
Other IDE with Java extension is fine as well

## Start Docker for simple development
Open terminal at root directory of repo
### MYSQL
`docker-compose -f src/main/docker/mysql.yml up -d`

### JHipster Registry
`docker-compose -f src/main/docker/jhipster-registry.yml up -d`

## Configurate MYSQL Database
Connect to localhost:3306 with your root account (default account)<br>

### User and Privileges
Create a new user under **Users and Privileges** with credentials below:<br>
username: user<br>
password: User1234<br>
Assign associate Administrative Roles<br>

### Schema
Create a schema with name **clubmanagement**


## Run Application via Terminal
`mvnw`

## Setup Configuration For Build and Run (Optional)
This is to make the running of application with one click in Intellij
### Package the repo
`mvn package`

### Create a JAR Application Configuration
* Select the Path to JAR with the jar file create in target directory
* Add Maven Goal Before launch
`package -DskipTests`

### Run the Application
* Select the configuration
* Click on **Run** button
