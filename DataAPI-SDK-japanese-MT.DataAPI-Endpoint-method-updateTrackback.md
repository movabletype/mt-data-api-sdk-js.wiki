# updateTrackback

Update a trackback ping.
```text
PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|trackbackPingId | Number &#124; Object &#124; Function |&#42;| TrackbackPing ID|
|trackbackPingData | Object &#124; HTMLFormElement |&#42;| A trackback data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.updateTrackback(siteId, trackbackPingId, trackbackPingData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
