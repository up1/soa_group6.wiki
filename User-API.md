## Create a user
**POST /users**

request
```
{
    "username": "melonmint",
    "first_name": "Thanaphat",
    "last_name": "Thanawatpanya",
    "role": 0,
    "department":
    {
        "id": 4
    }
}
```

response
- success
```
{
    "success":
    {
        "message": "User has been created",
        "username": "melonmint",
        "password": "6c8a9f5d-ee05-4e96-a3ff-8462d9fe7129",
    }
}
```
- error
```
{
    "error":
    {
         "message": "User cannot be created"
    }
}
```

## Get a user information
**GET /users/:id**<br>
**GET /users?u={username}**

response
```
{
    "id": 11,
    "username": "melonmint",
    "first_name": "Thanaphat",
    "last_name": "Thanawatpanya",
    "role": 0,
    "department":
    {
        "id": 2,
        "name": "Developer"
    },
    "password_changed": false
}
```

## Delete a user
**DELETE /users**

request
```
{
    "id": 11
}
```

response
```
{
    "message": "User has been deleted!"
}
```

## Let's user update username by him self.
**PUT /users/selfUpdate/username**

request
```
{
    "id": 11,
    "username": "melonmint",
    "password": "123456"
}
```

response
```
{
    "message": "Your information has been updated!"
}
```

## Let's user update password by him self.
**PUT /users/selfUpdate/password**

request
```
{
    "id": 11,
    "oldPassword": "1234567",
    "newPassword": "123456"
}
```

response
```
{
    "message": "Your information has been updated!"
}
```

## Update user information
**PUT /users**

request
```
{
    "id": 11,
    "username": "melonmint",
    "first_name": "Thanaphat",
    "last_name": "Thanawatpanya",
    "department":
    {
        "id": 4
    }
}
```
response
```
{
    "message": "Your information has been updated!"
}
```

## Reset password
**PUT /users/resetPwd**

request
```
{
    "id": 11
}
```
response
```
{
    "message": "Password has reset!"
}
```