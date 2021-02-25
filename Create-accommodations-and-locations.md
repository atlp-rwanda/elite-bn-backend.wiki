# Creating accommodations manual 
  As travel administrator, I want to be able to create accommodation facilities, so that requesters can view/select them when planning their 
  travels.
## Overview of this Wiki
  1. Entering and sending request
  2. Verify token for the travel admin
  3. Add the permission name 

* Entering information and sending requests 
  1. After cloning this repo, use `npm install` to install all dependencies and libraries. Then use `npm start` to start the server
  2. Navigate to the `accommodation` route which is `http://localhost:5000/api/v1/accomodation/` assuming that `http://localhost:5000` is your 
     application address
  3. Enter the information in the following format
***

      {
        "image": "IMAGE FOR THE GIVEN ACCOMMODATION",
        "name": "NAME OF THE ACCOMMODATION [REQUIRED]",
        "description": "DESCRIPTION OF THE ACCOMMODATION [REQUIRED]",
        "capacity": "CAPACITY AND THE ACCOMMODATION [REQUIRED]",
        "cost": "COST OF THE ACCOMMODATION [REQUIRED]",
        "averageRating": "AVERAGE RATING FOR THE ACCOMMODATION",
        "facilities": "FACILITIES FOR THE GIVEN ACCOMMODATION"
      }

***
Note: The above information should be inserted in the body of the request. In postman, it should be entered in form of raw JSON or form-data. And this could be a POST,GET,UPDATE or DELETE request.

* Verify token for the travel admin
  To verify the token for the travel admin you must first sign in the travel admin then use his token to create, update or delete an 
  accommodation otherwise you can use the requester's or travel admin's token for querying all the available accommodations.
*  Add the permission name 
   The travel admin needs to add the permission name before he/she creates, updates or deletes an accommodation
