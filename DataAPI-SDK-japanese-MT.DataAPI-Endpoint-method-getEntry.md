# getEntry

ブログ記事のデータを取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-entries-get">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|entryId | Number &#124; Object &#124; Function |&#42;| ブログ記事ID |
|params | Object | | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getEntry(siteId, entryId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
api.getEntry(siteId, entryId, {fields: "title,permalink,date"}, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
