# Project: Apartment

## End-point: Get apartment list
### Method: GET
>```
>{{server}}/api/apartments
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes
>200 Success

>401 Unauthorized

>403 Forbid

## End-point: Create apartment
### Method: POST
>```
>{{server}}/api/apartments
>```
### Body (**raw**)

```json
{
    "Address": "Mano gatve 4",
    "Floor": 1,
    "Number": 54,
    "Area": 12.2,
    "Rating": 1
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

## End-point: Get apartment
### Method: GET
>```
>{{server}}/api/apartments/2
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user2}}|string|

### Response codes
>200 Success

>401 Unauthorized

>403 Forbid

>404 Not found

## End-point: Update apartament
### Method: PUT
>```
>{{server}}/api/apartments/7
>```
### Body (**raw**)

```json
{
    "Rating": 174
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

>422 Unprocessable Entity

## End-point: Delete apartment
### Method: DELETE
>```
>{{server}}/api/apartments/7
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