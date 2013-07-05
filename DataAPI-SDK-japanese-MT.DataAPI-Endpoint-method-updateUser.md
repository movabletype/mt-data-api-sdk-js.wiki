# updateUser

Update an user.
```text
PUT https://your-host/your-mt-api.cgi/v1/users/:user_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function |&#42;| User ID|
|userData | Object &#124; HTMLFormElement |&#42;| A user data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.updateUser(userId, userData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
