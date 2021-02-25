## Sign Up Manual
As a user, I want to be able to sign up to the application, so that I can have my own account.

### Overview of the wiki:
>1. Entering and sending the request
>2. Verifying the account from a link provided in the email 

### 1. Entering information and sending the request
1. After cloning this repo, use `npm install` to install all dependencies and libraries. Then use `npm start` to start the server
2. Navigate to the signup route which is `http://localhost:5000/api/v1/users/signup` assuming that `http://localhost:5000` is your application address
3. Enter the information in the following format
```javascript
{
  "firstName": "YOUR FIRST NAME [REQUIRED]",
  "lastName": "YOUR LAST NAME [REQUIRED]",
  "email": "YOUR VALID EMAIL [REQUIRED]",
  "password": "THE STRONG PASSWORD [REQUIRED]"
}
```
>**Note:** The above information should be inserted in the body of the request. In postman, it should be entered in form of raw JSON. And this should be a `POST` request.

### 2. Verifying the account from a link provided in the email 
After you have sent your request, it is necessary to check your email for a verification email. Inside that email, you will find the verification link which will redirect you to the verification phase. Note that the link by default has `http://localhost:5000` as the application address. If it returns an error, just replace `http://localhost:5000` with the application address.
Upon successful verification of the email address, you should get a message saying that the account was successfully verified.

  



