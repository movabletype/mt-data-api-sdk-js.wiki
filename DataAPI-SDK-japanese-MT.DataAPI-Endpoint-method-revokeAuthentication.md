# revokeAuthentication

セッションを破棄します。このメソッドはいわゆる「ログアウト」に相当する処理を行います。
<div class="highlight"><pre>DELETE https://your-host/your-mt-api.cgi/v1/authentication <a href="https://github.com/movabletype/Documentation/wiki/data-api-authentication-revokeauthentication">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.revokeAuthentication(function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
