##  Get token
**POST /auth**<br>

request<br>
```
{
    "username": "user".
    "password": "pass"
}
```
response<br>
```
{
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6InVzZXIiLCJwYXNzd29yZCI6InVzZXIifQ.pOYMuAGu_3P-itsY8MfikZgRW-aaC5fmk-O4lds94Xs"
}
```

## Get token data
**GET /auth?token={token}**

response<br>
```
{
    "iss": "DocuPool",
    "sub": "user",
    "iat": 1492447382967,
    "id": 11,
    "username": "melonmint",
    "admin": false,
    "first_name": "Thanaphat",
    "last_name": "Thanawatpanya",
    "password_changed": false,
    "department":
     {
         id: 2
         name: "Developer"
     },
}
```

## Refresh token
**GET /auth/refreshtoken**<br>

response
```
{
    "token": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VybmFtZSI6InVzZXIiLCJwYXNzd29yZCI6InVzZXIifQ.pOYMuAGu_3P-itsY8MfikZgRW-aaC5fmk-O4lds94Xs"
}
```
