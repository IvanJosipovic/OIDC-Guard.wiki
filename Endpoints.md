OIDC-Guard contains the following endpoints:

## Auth
Returns OK or Unauthorized 
## Signin
Signs-In the using the OIDC flow and saves the claims into a cookie
## Signout
Signs-Out the current user
## UserInfo
Displays a Dictionary of claims
```json
{
  "aud": "7c9368e5-08df-4d44-8e9f-4e293bc56ceb",
  "idp": "https://sts.windows.net/9188040d-6c67-4c5b-b112-36a304b66dad/",
  "name": "Ivan J",
  "oid": "a6a18c2f-066d-43df-b1ba-ff8bfe5918b1",
  "preferred_username": "ivanjosipovic@email.com",
  "tid": "72740055-b0b0-4c36-8ff7-0811f93a0a3f",
  "uti": "UyqzI9UJhEeDOGrxvJY0AA"
}
```