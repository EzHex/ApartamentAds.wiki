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

## End-point: Delete comment
### Method: DELETE
>```
>{{server}}/api/apartments/1/rooms/1/objects/1/comments/2
>```

### 🔑 Authentication bearer

|Param|value|Type|
|---|---|---|
|token|{{admin}}|string|

