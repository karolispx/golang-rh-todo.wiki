## Introduction
**Jenkins is used for setting up continuous integration and continuous delivery environments.**
As of right now, it's hosted on an **Amazon Linux Instance** and does nothing until a release is published in this repository. 
***
**Once a new release is published - it performs several tasks in order:**
1. It clones `master` branch of this repository, `git clone ...`.
2. It installs go dependencies, `go get ...`.
3. It runs tests (there aren't any tests yet).
4. It builds a binary file from GoLang, `go build ...`.
5. It builds a docker image by using **Dockerfile** that can be found in the root directory of the repository ,`docker build ...`.
6. It pushes this new docker image to docker hub, `docker push ...`.

Full code for the pipeline can be found in **Jenkinsfile** file that can be found in the root directory of the repository.

***

Once the new docker image is published to docker hub, ideally **Openshift** would pick it up and redeploy it onto the cluster - I've hit a roadblock with **Openshift's Triggers** so the final step of the deployment still has to be done manually. for now.

***

## Server setup for Jenkins
### 1. Setup Amazon Linux Instance:
I've used this article to get started https://d1.awsstatic.com/Projects/P5505030/aws-project_Jenkins-build-server.pdf - it was missing some bits and pieces, but most of it was there. Once you have the Instance, inbound ports, ssh keys etc. setup - you can finalize the setup by running commands below:

### 2. Install Java and JDK:
- `sudo yum install java-1.8.0`
- `sudo yum install java-1.8.0-openjdk-devel`

### 3. Install Jenkins:
- `sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins.io/redhat-stable/jenkins.repo`
- `sudo rpm --import http://pkg.jenkins.io/redhat-stable/jenkins.io.key`
- `sudo yum install jenkins`
- `sudo service jenkins start`

### 4. Install Docker - used for docker build/push:
- `sudo yum install docker`
- `sudo service docker start`
- `sudo usermod -a -G docker jenkins`
- `sudo usermod -a -G docker jenkins`

### 5. Install Git - used for cloning git repository:
- `sudo yum install git`

### 6. Install Go Tools - used for installing dependencies, tests, building binary:
- `sudo wget https://dl.google.com/go/go1.12.1.linux-amd64.tar.gz`
- `tar -xzf go1.12.1.linux-amd64.tar.gz`
- `export GOROOT=/home/ec2-user/go`
- `export PATH=$PATH:$GOROOT/bin`
- `export GOBIN=$GOROOT/bin`
- `mkdir ~/golang/ `
- `export GOPATH=~/golang/ `
- `export PATH=$GOPATH/bin:$PATH`

**At this stage, if everything went well - you should have a server that's got Jenkins, Docker, Git and Go on it. The PDF provided above shows how to access Jenkins's Dashboard and get started.**

***

## Setup Jenkins
### 1. Install recommended plugins.

### 2. Setup additional plugins:
- https://wiki.jenkins.io/display/JENKINS/Pipeline+Plugin
- https://wiki.jenkins.io/display/JENKINS/Generic+Webhook+Trigger+Plugin
- https://wiki.jenkins-ci.org/display/JENKINS/Go+Plugin - configure through Manage Jenkins > Global Tool Configuration.
- https://wiki.jenkins.io/display/JENKINS/Github+Plugin - configure through Manage Jenkins > Global Tool Configuration.

### 3. Set up credentials for docker hub that are needed for pushing docker images:
- Setup global credentials, scope: 'Global (Jenkins, nodes, items, all child items, etc)', make sure username and password are valid for logging into https://hub.docker.com/.
- Give ID: DOCKER-HUB-CREDENTIALS

***

## Pipelines
- In Jenkin's dashboard, click on `New Item`.
- Give it a name, select `Pipeline` and save it, which should take you to `Configure` page.
- Under `Build Triggers`, select `Generic Webhook Trigger` and add token.
- Under `Pipeline`, definitetion should be `Pipeline script from SCM`, provide repository details where **Jenkinsfile** can be found. 
- Save your changes.
- In Github Repository, visit Settings > Webhooks and add a new webhook. Make sure you've only selected `Release published.`, Content type is `application/json`, Payload URL is `http://<public-url-of-your-jenkins-install>:8080/generic-webhook-trigger/invoke?token=<your token that you added above>`. 
- To test the pipeline - publish a new release in the repository or `Build Now` button on Pipeline page.

