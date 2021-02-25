# Logout

As an authenticated user, I want to be able to logout, so that none else can access my account as well.

## Overview of the wiki:
>1. Logging out of the application 

## 1. Logging out of the application
To log out of the application, you just need to fire a `GET` request on `http://localhost:5000/api/v1/users/logout`
>**Note:** Logging out will set the user token to null and to continue with your session, you need to sign in again