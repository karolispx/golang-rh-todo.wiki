**Complete Swagger Documentation can be found here:** https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3/
***

## 1. Registration 
### Requirements:
* Email address, password and password2 must exist in the payload and may not be empty.
* Email address must be valid.
* No more than 1 user with the same email address.
* Password and password2 must match.

### Behind The Scenes:
User provides email address, password and password2 (repeat password). If requirements above are met - the password is hashed (`bcrypt.GenerateFromPassword`) and it's stored in the database along with user's email address and some other information. JSON Web Token is generated and returned back to the user. Expiration of this token is 7 days (10080 minutes).

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/authentication/post_auth_register

---

## 2. Login
### Requirements:
* Email address and password must exist in the payload and may not be empty.
* Check if a user exists with the email address provided, if so, check if the password provided (+hashed) matches the password that's in the database for this user when it's also hashed.

### Behind The Scenes:
User provides email address and password. If requirements above are met, JSON Web Token is generated and returned back to the user. Expiration of this token is 7 days (10080 minutes).

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/authentication/post_auth_login