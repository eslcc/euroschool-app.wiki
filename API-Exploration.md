This page shall document our exploration of the MySchool "API".

## Login

POST to `https://es.msm.io/` with the parameters
* `user_email`: the user's email
* `user_password`: the user's password
Response code will be either 302 with a `Location` of `./` on success or 302 with a `Location` of `/login.php?m=3&email=USER_EMAIL` on failure.

Additionally, the `PHPSESSID` cookie will be set. This is the login session. This is important.