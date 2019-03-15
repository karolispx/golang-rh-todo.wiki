## Before you get started:
* Install PostgreSQL Client on your machine to make your life easier, I'm using **Postico** (https://eggerapps.at/postico/) on a macOS.
* You will need to have a PostgreSQL Database. It doesn't really matter where it exists as long as it works.
    - Can just use something like **Amazon RDS** (https://aws.amazon.com/rds/postgresql/) - which is free if you have **AWS Free Tier** (https://aws.amazon.com/free/) account.
* You will need to have **AWS EC2 Instance** (https://aws.amazon.com/ec2/) or similar. **AWS EC2 Instances** are also free to use if you have **AWS Free Tier** (https://aws.amazon.com/free/) account.
***


## Server Requirements

* PostgreSQL Database.
***

## Setup on a server
### 1. Setup **Linux Ubuntu EC2 Instance**.

### 2. Open ports on EC2 Instance:
- Click on **launch-wizard-2** under Instance description.
- Add inbound rule (custom tcp) **8001** & ssh **22** (source: anywhere).

### 3. SSH into the server using **.pem key**:
- Run `ssh -i ~/.ssh/<yourkey>.pem ubuntu@<server IP>`.

### 4. Setup PostgreSQL DB:
- Create database tables. Database table structure can be found on the homepage of the repository: https://github.com/karolispx/golang-rh-todo (in README.MD file).

### 5. Generate ssh key on server & add to git repo as deploy key:

- Run `cd /.ssh` & run `ssh-keygen` & copy contents of `id_rsa.pub` file.

### 6. Create folder for the project on server:
- Run `cd` & run `mkdir public_html` & `cd public_html`.

### 7. Clone the repo onto the server:
- Run `git clone git@github.com:karolispx/golang-rh-todo.git` inside the **public_html** folder.

### 8. Create **app-output.log** file:
 - Run `touch app-output.log` inside the **public_html** folder.

### 9. Create **config.json** from **config.sample.json**:
- CD into project folder `cd golang-rh-todo`.
- Copy file & create new one `cp config.sample.json config.json`.
- Modify config.json - enter proper site URL, DB info etc `nano config.json`.

### 10. Start app in the background and write output to the **.log** file:
- CD into project folder `cd golang-rh-todo`.
- `./golang-rh-todo > /home/ubuntu/public_html/app-output.log 2>&1 &`.
- 
---

## Debugging
- CD into **public_html** folder:
- Run`cd public_html` and run `cat app-output.log`.

---

## Restarting the App
- App can be killed by running `kill <PID>` or by rebuilding the app and pulling down latest version of the code with updated binary file.
1. Run `ps aux` to get the **PID** of `./golang-rh-todo`.
2. Run `kill <PID>` to kill the App.

---

## Rebuilding the App

1. CD into project folder locally `/<path to go folder>/go/src/github.com/karolispx/golang-rh-todo`.
2. Run `env GOOS=linux GOARCH=amd64 go build` - will rebuild for linux.

- Other parameters available for **build**: https://www.digitalocean.com/community/tutorials/how-to-build-go-executables-for-multiple-platforms-on-ubuntu-16-04