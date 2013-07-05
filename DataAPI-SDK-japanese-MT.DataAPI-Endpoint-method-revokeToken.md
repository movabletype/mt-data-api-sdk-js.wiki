# revokeToken

Invalidate current access token. This is not logout. If the browser has active session ID, new access token can be obtained easily.
```text
DELETE https://your-host/your-mt-api.cgi/v1/token
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.revokeToken(function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
