# getTrackback

Retrieve a trackback ping.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|trackbackPingId | Number &#124; Object &#124; Function |&#42;| TrackbackPing ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.getTrackback(siteId, trackbackPingId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getTrackback(siteId, trackbackPingId, {fields: "title,excerpt,url"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
