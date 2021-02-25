# Book Accommodation

As a requester or manager, I should be able to book accommodation, so that I can be assured of accommodation at my destination.

## Overview of the wiki:
> 1. Introduction
> 2. Booking accommodation
> 3. Querying all available accommodations
> 4. Querying all booked accommodations

## 1. Introduction
Before booking an accommodation, it is necessary to query all available accommodations to get a clear view of all accommodation details that will be needed in the `Booking accommodation` section
## 2. Booking accommodation
To book an accommodation, first you have to have logged in the application and still having a token provided after log in. This endpoint's route is `http://localhost:5000/api/v1/booking/book` assumming that `http://localhost:5000/` is your application root endpoint. In addition to this, it is `POST` request
 ### 2.1 Entering the token
The token should be entered as a `Bearer token`. It is recommended to use the following steps
> 1. In postman, click on the Authorization tab
> 2. In the left side, click the drop down and select Bearer Token
> 3. On the box provided on the right side, paste the token. It is not necessary to rewrite the word Bearer because you have already chosen the option.
### 2.2 Entering body information
Information in the body part are as follows
```javascript
{
  "checkinDate": "mm-dd-yyyy",
  "checkoutDate": "mm-dd-yyyy,
  "AccomodationId" : 0
}
```
Where the **checkinDate** and **checkoutDate** are the date in which you will reach in the hotel and the date on which you will leave it respectively.

### 2.3 Entering the permission
As stated, only the requester and the manager should book accommodations. Therefore, in the headers, you should enter the Key named `permission_name` and having a value of `book_accomodation`
## 3. Querying all available accommodations
To query all available accommodations, you need to fire a `GET` request on `http://localhost:5000/api/v1/booking/availableAccomodations` after passing a token. 

## 4. Querying all booked accommodations

To query all booked accommodations, you need to fire a `GET` request on `http://localhost:5000/api/v1/booking/availableAccomodations` after passing a token.

