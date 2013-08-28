# listPermissionsForUser

指定したユーザーの権限一覧を取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/users/:user_id/permissions <a href="https://github.com/movabletype/Documentation/wiki/data-api-permissions-list">詳細</a></pre></div>
 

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
api.listPermissionsForUser(userId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
var params = {
  fields: "undefined"
};
api.listPermissionsForUser(userId, params, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
