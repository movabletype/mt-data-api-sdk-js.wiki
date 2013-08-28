# listTrackbacksForEntry

Retrieve a list of trackback pings for an entry.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/trackbacks <a href="https://github.com/movabletype/Documentation/wiki/data-api-trackbacks-listbyentries">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|entryId | Number &#124; Object &#124; Function | yes | Entry ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.listTrackbacksForEntry(siteId, entryId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
var params = {
  fields: "title,excerpt,url"
};
api.listTrackbacksForEntry(siteId, entryId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
