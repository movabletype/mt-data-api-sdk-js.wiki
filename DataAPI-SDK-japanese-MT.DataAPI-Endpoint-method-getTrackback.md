# getTrackback

トラックバックのデータを取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-trackbacks-get">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|trackbackPingId | Number &#124; Object &#124; Function |&#42;| トラックバックピングID|
|params | Object | | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getTrackback(siteId, trackbackPingId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```

Or

```javascript
api.getTrackback(siteId, trackbackPingId, {fields: "title,excerpt,url"}, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
