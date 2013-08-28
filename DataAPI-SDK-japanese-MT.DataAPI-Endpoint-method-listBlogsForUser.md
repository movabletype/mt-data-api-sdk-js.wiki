# listBlogsForUser

指定したユーザーが権限を持っているブログの一覧を取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/users/:user_id/sites <a href="https://github.com/movabletype/Documentation/wiki/data-api-blogs-listbyuser">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | | オプション |
|userId | Number &#124; Object &#124; Function |&#42;| ユーザーID |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.listBlogsForUser(userId, function(response) {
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
  includeIds: "1,2,3,4",
  fields: "name,description,url,archiveUrl"
};
api.listBlogsForUser(userId, params, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
