# getBlog

ブログの情報を取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:blog_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-blogs-get">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | | オプション |
|blogId | Number &#124; Object &#124; Function |&#42;| ブログID |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getBlog(blogId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
api.getBlog(blogId, {fields: "name,description,url,archiveUrl"}, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
