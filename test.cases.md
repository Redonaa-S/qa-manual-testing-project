# Test Cases - Login Page

## TC-01: Valid Login

Steps:
1. Open the login page
2. Enter username: tomsmith
3. Enter password: SuperSecretPassword!
4. Click Login

Expected Result:
User should log in successfully and be redirected to the secure area

Screenshot:
![Valid login](screenshots/login-success.png)


## TC-02: Invalid Password

Steps:
1. Enter username: tomsmith
2. Enter incorrect password
3. Click Login

Expected Result:
Error message should appear

Screenshot:
![Invalid login](screenshots/invalid-login.png)

## TC-03: Invalid Username

Steps:
1. Enter incorrect username
2. Enter valid password
3. Click Login

Expected Result:
An error message should be displayed
 Screenshot:
![Invalid username](screenshots/invalid-username.png)


## TC-04: Empty Fields

Steps:
1. Leave username empty
2. Leave password empty
3. Click Login

Expected Result:
The system should show a validation message

Screenshot:
![Empty fields](screenshots/empty-fields.png)

## TC-05: Logout Functionality

Steps:
1. Login with valid credentials
2. Click on Logout button

Expected Result:
User should be logged out and redirected to login page

![Logout](screenshots/logout.png)
