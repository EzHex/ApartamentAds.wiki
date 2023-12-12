# Project: Object

## End-point: Get object list
### Method: GET
>```
>{{server}}/api/apartments/8/rooms/2/objects
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>401 Unauthorized

>403 Forbid

## End-point: Create object
### Method: POST
>```
>{{server}}/api/apartments/1/rooms/1/objects
>```
### Body (**raw**)

```json
{
    "name": "Vazonas42453",
    "description": "Vaza",
    "image": "yes/to/image",
    "grade": 111
}
```

### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>201 Created

>401 Unauthorized

>422 Unprocessable Entity

## End-point: Get object
### Method: GET
>```
>{{server}}/api/apartments/8/rooms/2/objects/1
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>401 Unauthorized

>403 Forbid

>404 Not found

## End-point: Update object
### Method: PUT
>```
>{{server}}/api/apartments/8/rooms/2/objects/1
>```
### Body (**raw**)

```json
{
    "description": "Vaza",
    "image": "yes/to/ghhg",
    "grade": 123
}
```

### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>401 Unauthorized

>403 Forbid

>404 Not found

## End-point: Delete object
### Method: DELETE
>```
>{{server}}/api/apartments/8/rooms/2/objects/1
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>204 No content

>401 Unauthorized

>403 Forbid

>404 Not found