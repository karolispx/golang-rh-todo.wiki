## Before you get started:
* Install PostgreSQL Client on your machine to make your life easier, I'm using **Postico** (https://eggerapps.at/postico/) on a macOS.
* You will need to have a PostgreSQL Database. It doesn't really matter where it exists as long as it works.
    - Can just use something like **Amazon RDS** (https://aws.amazon.com/rds/postgresql/) - which is free if you have **AWS Free Tier** (https://aws.amazon.com/free/) account.
* You will need to have **Openshift Account** (https://www.openshift.com/trial/).
***

### 1. Setup PostgreSQL DB:
- Create database tables. Database table structure can be found on the homepage of the repository: https://github.com/karolispx/golang-rh-todo (in README.MD file). 
- Keep note of host, database name, username, password and port. Make sure appropriate ports are whitelisted.

### 2. Build GO executable locally (in root directory of the project):
- `env GOOS=linux GOARCH=amd64 go build -o bin/golang-rh-todo` 
    - this will create **golang-rh-todo** binary file and drop it into **bin** directory.

### 3. Build docker image locally (in root directory of the project):
- `docker build -t karolispx/golang-rh-todo:latest .`
    - this will refer to the **Dockerfile** in root directory of the project.

### 4. Push docker image to Docker Hub:
**You will need to have an account with Docker Hub before you can push anything up.**
- `docker push karolispx/golang-rh-todo`
    - verify that it has been pushed successfully - https://cloud.docker.com/repository/docker/karolispx/golang-rh-todo

### 5. Openshift:
- Modify Openshift Template if necessary (os-template.json).
- Log into Openshift console and click on **Add To Project**.
- Select **Import YAML/ JSON** and upload the **os-template.json** file.
- Set up environmental variables, change details if necessary.
- Go to **Overview**, expand your application and click on **Routes** link.
- Set up routes, test, voila!