# listBlogsForUser

Retrieve a list of blogs for an user.
```text
GET https://your-host/your-mt-api.cgi/v1/users/:user_id/sites
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function |&#42;| User ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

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
