# getToken

現在の(既に認証済みの)セッションからアクセストークンを取得します
```text
POST https://your-host/your-mt-api.cgi/v1/token
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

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
