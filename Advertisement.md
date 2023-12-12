# Project: Advertisement

## End-point: Get ad list
### Method: GET
>```
>{{server}}/api/ads
>```

### Response codes
>200 Success

## End-point: Create ad
### Method: POST
>```
>{{server}}/api/ads
>```
### Body (**raw**)

```json
{
    "Title": "Reklama",
    "Description": "Reklamos aprašymas",
    "ApartmentId": 3,
    "Price": 500
}
```

### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user2}}|string|

### Response codes

>200 Success

>404 Not found

## End-point: Get ad
### Method: GET
>```
>{{server}}/api/ads/4
>```

## End-point: Get ad (registered user)
### Method: GET
>```
>{{server}}/api/ads/4
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>404 Not found

## End-point: Delete ad
### Method: DELETE
>```
>{{server}}/api/ads/3
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user2}}|string|

### Response codes

>204 No content

>401 Unauthorized

>403 Forbid

>404 Not found

## End-point: Ad exists
### Method: POST
>```
>{{server}}/api/ads/exists
>```
### Body (**raw**)

```json
{
    "apartmentId": 11
}
```

### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>404 Not found