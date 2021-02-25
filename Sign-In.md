# **Sign In into the application**
A user should be able to sign in into the application whether manually or they can use the second alternative which is to sign in using his social media accounts(i.e: Facebook, Google)
## Overview of this Wiki
1. Entering and sending the request
2. Providing registered credentials 
## Entering information and sending requests
1. After cloning this repo, use `npm install` to install all dependencies and libraries. Then use `npm start` to start the server
2. Navigate to the `SignIn` route which is `http://localhost:5000/api/v1/users/signin` assuming that `http://localhost:5000` is your application address or using your social media accounts(i.e: Facebook or Google) by using this route `http://localhost:5000/api/v1/users/oauth/google` and `http://localhost:5000/api/v1/users/oauth/facebook` respectively.  
3. Enter the information in the following format 

***

    {
      "email": "YOUR REGISTERED EMAIL [REQUIRED]",
      "password": "YOUR PASSWORD [REQUIRED]"
    }

***
Note: The above information should be inserted in the body of the request. In postman, it should be entered in form of raw JSON. And this should be a `POST` request.