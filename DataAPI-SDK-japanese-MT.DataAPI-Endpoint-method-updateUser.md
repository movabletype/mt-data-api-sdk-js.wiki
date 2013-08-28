# updateUser

ユーザー情報を更新します
<div class="highlight"><pre>PUT https://your-host/your-mt-api.cgi/v1/users/:user_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-users-update">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function |&#42;| ユーザーID |
|userData | Object &#124; HTMLFormElement |&#42;| 更新するユーザーデータ |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.updateUser(userId, userData, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
