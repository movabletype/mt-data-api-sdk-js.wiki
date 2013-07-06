# listBlogsForUser

指定したユーザーが権限を持っているブログの一覧を取得します
```text
GET https://your-host/your-mt-api.cgi/v1/users/:user_id/sites
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | no | Options|
|userId | Number &#124; Object &#124; Function |&#42;| ユーザーID |
|callback | Function | no| |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.listBlogsForUser(userId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
var params = {
  includeIds: "1,2,3,4",
  fields: "name,description,url,archiveUrl"
};
api.listBlogsForUser(userId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
