# Project: Auth

## End-point: Register
### Method: POST
>```
>{{server}}/api/register
>```
### Body (**raw**)

```json
{
    "userName": "Arnas36",
    "email": "mee@gmail.com",
    "password": "VeryStrongPassword1!"
}
```

### Response codes

>201 Created

>400 Bad request

## End-point: Login
### Method: POST
>```
>{{server}}/api/login
>```
### Body (**raw**)

```json
{
    "userName": "Arnas36",
    "password": "VeryStrongPassword1!"
}
```

### Response codes

>201 Created

>400 Bad request