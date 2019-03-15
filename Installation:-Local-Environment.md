## Before you get started:
* Install PostgreSQL Client on your machine to make your life easier, I'm using **Postico** (https://eggerapps.at/postico/) on a macOS.
* You will need to have a PostgreSQL Database. It doesn't really matter where it exists as long as it works.
    - Can install postgreSQL locally or just use something like **Amazon RDS** (https://aws.amazon.com/rds/postgresql/) - which is free if you have **AWS Free Tier** (https://aws.amazon.com/free/) account.
***

### 1. Setup project folder & clone this repo.
### 2. Setup PostgreSQL DB:
- Create database tables. Database table structure can be found on the homepage of the repository: https://github.com/karolispx/golang-rh-todo (in README.MD file).
### 3. Create **config.json** from **config.sample.json**:
- CD into project folder.
- Copy file & create new one `cp config.sample.json config.json`.
- Modify config.json - enter proper site URL, DB info etc `nano config.json`.
### 4. Start app:
- Run `go run main.go` to start the App with default **port** from **config.json**. 
- To stop it properly and be able to reuse the port press **ctrl + C**.
