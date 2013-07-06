# revokeToken

アクセストークンを破棄します。このメソッドはセッションを破棄しないので、このメソッドでアクセストークンを破棄した後でもアクセストークンは簡単に再発行することができます。

認証された状態を完全に破棄する、いわゆる「ログアウト」に相当する処理を行うためには[[revokeAuthentication|DataAPI SDK japanese MT.DataAPI Endpoint method revokeAuthentication]]を呼び出す必要があります。
```text
DELETE https://your-host/your-mt-api.cgi/v1/token
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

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
