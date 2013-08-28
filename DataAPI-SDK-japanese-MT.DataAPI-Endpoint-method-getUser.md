# getUser

ユーザーのデータを取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/users/:user_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-users-get">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function |&#42;| ユーザーID |
|params | Object | | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getUser(userId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
api.getUser(userId, {fields: "displayName,email,url,userpicUrl"}, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
