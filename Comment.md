# Project: Comment

## End-point: Get comment list
### Method: GET
>```
>{{server}}/api/apartments/1/rooms/1/objects/1/comments
>```
### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{user1}}|string|

### Response codes

>200 Success

>401 Unauthorized

>403 Forbid

## End-point: Create comment
### Method: POST
>```
>{{server}}/api/apartments/1/rooms/1/objects/1/comments
>```
### Body (**raw**)

```json
{
    "Content": "Tekstas komentare 2"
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

## End-point: Delete comment
### Method: DELETE
>```
>{{server}}/api/apartments/1/rooms/1/objects/1/comments/2
>```

### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{admin}}|string|

### Response codes

>204 No content

>401 Unauthorized

>403 Forbid

>404 Not found