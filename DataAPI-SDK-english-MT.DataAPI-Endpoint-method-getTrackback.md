# getTrackback

Retrieve a trackback ping.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-trackbacks-get">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|trackbackPingId | Number &#124; Object &#124; Function | yes | TrackbackPing ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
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
