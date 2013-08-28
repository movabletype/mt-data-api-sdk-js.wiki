# getStatsProvider

指定したブログで設定済みのアクセス解析連携アドオンの情報を取得します
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/stats/provider <a href="https://github.com/movabletype/Documentation/wiki/data-api-statistics-getprovider">詳細</a></pre></div>
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.getStatsProvider(siteId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  if (! response.id) {
    // このブログには設定済みのアクセス解析連携アドオンがありません
    return;
  }

  // response.id
});
```
