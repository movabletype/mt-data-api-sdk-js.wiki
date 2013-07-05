# authenticate

Create a new session and access token. This is like login.
```text
POST https://your-host/your-mt-api.cgi/v1/authentication
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.authenticate({
  username: "USERNAME",
  password: "PASSWORD",
  remember: true
}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  api.storeTokenData(response);
  api.listEntries(blogId, function(response) {
    // Do stuff
  });
});
```
