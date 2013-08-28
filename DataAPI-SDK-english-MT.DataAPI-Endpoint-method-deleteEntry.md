# deleteEntry

Delete an entry.
<div class="highlight"><pre>DELETE https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-entries-delete">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|entryId | Number &#124; Object &#124; Function | yes | Entry ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.deleteEntry(siteId, entryId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
