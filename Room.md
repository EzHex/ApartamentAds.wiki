# Project: Room

## End-point: Get room list
### Method: GET
>```
>{{server}}/api/apartments/8/rooms
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>401 Unauthorized

>403 Forbid

## End-point: Create room
### Method: POST
>```
>{{server}}/api/apartments/1/rooms
>```
### Body (**raw**)

```json
{
    "Name": "Kambarys",
    "Grade": 15.5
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

## End-point: Get room
### Method: GET
>```
>{{server}}/api/apartments/1/rooms/1
>```

### Response codes

>200 Success

>401 Unauthorized

>403 Forbid

>404 Not found

## End-point: Update room
### Method: PUT
>```
>{{server}}/api/apartments/8/rooms/1
>```
### Body (**raw**)

```json
{
    "Name": "Virtuve",
    "Grade": 15.5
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

## End-point: Delete room
### Method: DELETE
>```
>{{server}}/api/apartments/8/rooms/1
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>204 No content

>401 Unauthorized

>403 Forbid