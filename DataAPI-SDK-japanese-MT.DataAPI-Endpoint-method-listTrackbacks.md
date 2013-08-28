# listTrackbacks

トラックバックの一覧を取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks <a href="https://github.com/movabletype/Documentation/wiki/data-api-trackbacks-list">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|params | Object | | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.listTrackbacks(siteId, function(response) {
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
  fields: "title,excerpt,url"
};
api.listTrackbacks(siteId, params, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
