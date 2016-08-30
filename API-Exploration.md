This page shall document our exploration of the MySchool "API".

Unless otherwise stated, all requests require the `Cookie: PHPSESSID=SESSION_ID` header.

## Login

POST to `https://es.msm.io/` with the parameters
* `user_email`: the user's email
* `user_password`: the user's password
Response code will be either 302 with a `Location` of `./` on success or 302 with a `Location` of `/login.php?m=3&email=USER_EMAIL` on failure.

Additionally, the `PHPSESSID` cookie will be set. This is the login session. This is important.

## Account Info

GET `/content/common/account_edit.php`. The response is HTML (*bleurgh*) that needs to be scraped for the following fields:

* Full name: selector `#password_form > table > tbody > tr:nth-child(1) > td:nth-child(2)`
* Email: selector `#password_form > table > tbody > tr:nth-child(2) > td:nth-child(2)`
* User ID: selector `#password_form > table > tbody > tr:nth-child(3) > td:nth-child(2)`
* Group membership: ***TODO***