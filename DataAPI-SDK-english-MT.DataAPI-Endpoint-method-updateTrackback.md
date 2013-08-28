# updateTrackback

Update a trackback ping.
<div class="highlight"><pre>PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/trackbacks/:ping_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-trackbacks-update">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|trackbackPingId | Number &#124; Object &#124; Function | yes | TrackbackPing ID|
|trackbackPingData | Object &#124; HTMLFormElement | yes | A trackback data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.updateTrackback(siteId, trackbackPingId, trackbackPingData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
