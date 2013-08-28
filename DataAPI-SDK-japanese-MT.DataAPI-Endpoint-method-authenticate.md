# 注意
Webブラウザで認証を行う場合には、このメソッドを利用することは推奨されていません。
[[getAuthorizationUrl|DataAPI SDK japanese MT.DataAPI Core method getAuthorizationUrl]]メソッドで取得したURLにリダイレクトして認証を行う方法が推奨されています。

# authenticate

新しいセッションを確立し、アクセストークンを取得します。このメソッドはいわゆる「ログイン」に相当する処理を行います。
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/authentication <a href="https://github.com/movabletype/Documentation/wiki/data-api-authentication-authentication">詳細</a></pre></div>

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.authenticate({
  username: "USERNAME",
  password: "PASSWORD",
  remember: true
}, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  api.storeTokenData(response);
  api.listEntries(blogId, function(response) {
    // レスポンスデータを使った処理
  });
});
```
