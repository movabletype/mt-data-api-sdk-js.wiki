# getToken

Get a new access token related to current session.
```text
POST https://your-host/your-mt-api.cgi/v1/token
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.getToken(function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
