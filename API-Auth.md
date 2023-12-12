# Authorization

## POST Register
Create new user.

### Resource URL
`/api/register`

|Information|Result|
|---|---|
| Response format | JSON |
| Requires authentication | No |

### Parameters
| Name | Required | 
| --- | --- | 
| userName | required | 
| email | required | 
| password | required |

### Request

`{
    "userName": "Arnas36",
    "email": "mee@gmail.com",
    "password": "VeryStrongPassword1!"
}`

### Response

#### 201

`{
    "id": "095442e0-854f-41d5-80dd-d0baea460eeb",
    "userName": "Arnas36",
    "email": "mee@gmail.com"
}`

#### 400
`{ "error":"User with this username already exists" }`

or

`{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": "00-ad6b20bf66a56ee2895e1ca17eebf4d4-1a2587542b445b6a-00",
    "errors": {
        "UserName": [
            "The UserName field is required."
        ]
    }
}`
