# 注意
Webブラウザで認証を行う場合には、このメソッドを利用することは推奨されていません。
[[getAuthorizationUrl|DataAPI SDK japanese MT.DataAPI Core method getAuthorizationUrl]]メソッドで取得したURLにリダイレクトして認証を行う方法が推奨されています。

# authenticate

新しいセッションを確立し、アクセストークンを取得します。このメソッドはいわゆる「ログイン」に相当する処理を行います。
```text
POST https://your-host/your-mt-api.cgi/v1/authentication
```

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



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
    // Handle error
    return;
  }

  api.storeTokenData(response);
  api.listEntries(blogId, function(response) {
    // Do stuff
  });
});
```
