# getUser

ユーザー情報を取得します
```text
GET https://your-host/your-mt-api.cgi/v1/users/:user_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function |&#42;| ユーザーID |
|params | Object | no | オプション |
|callback | Function | no| |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getUser(userId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getUser(userId, {fields: "displayName,email,url,userpicUrl"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
