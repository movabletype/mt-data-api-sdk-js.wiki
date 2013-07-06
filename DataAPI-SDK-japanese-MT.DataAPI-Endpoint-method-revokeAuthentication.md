# revokeAuthentication

セッションを破棄します。このメソッドはいわゆる「ログアウト」に相当する処理を行います。
```text
DELETE https://your-host/your-mt-api.cgi/v1/authentication
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.revokeAuthentication(function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
