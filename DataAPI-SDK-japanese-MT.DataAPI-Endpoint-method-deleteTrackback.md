# deleteTrackback

トラックバックを削除します
```text
DELETE https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| ブログID |
|trackbackPingId | Number &#124; Object &#124; Function |&#42;| トラックバックピングID|
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.deleteTrackback(siteId, trackbackPingId, function(response) {
  if (response.error) {
    // エラー処理
    return;
  }

  // レスポンスデータを使った処理
});
```
