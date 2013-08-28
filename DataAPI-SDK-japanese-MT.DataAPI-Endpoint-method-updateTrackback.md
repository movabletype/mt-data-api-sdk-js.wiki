# updateTrackback

トラックバックを更新します
<div class="highlight"><pre>PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-trackbacks-update">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|trackbackPingId | Number &#124; Object &#124; Function |&#42;| トラックバックピングID|
|trackbackPingData | Object &#124; HTMLFormElement |&#42;| 更新するトラックバックデータ|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.updateTrackback(siteId, trackbackPingId, trackbackPingData, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
