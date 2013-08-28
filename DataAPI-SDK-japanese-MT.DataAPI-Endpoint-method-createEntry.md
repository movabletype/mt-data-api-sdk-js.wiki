# createEntry

ブログ記事を新規作成します
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries <a href="https://github.com/movabletype/Documentation/wiki/data-api-entries-insert">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|entryData | Object &#124; HTMLFormElement |&#42;| 作成するブログ記事データ |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.createEntry(siteId, entryData, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
