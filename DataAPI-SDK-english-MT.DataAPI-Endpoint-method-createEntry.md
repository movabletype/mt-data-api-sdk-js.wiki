# createEntry

Create a new entry.
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries <a href="https://github.com/movabletype/Documentation/wiki/data-api-entries-insert">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|entryData | Object &#124; HTMLFormElement | yes | A entry data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.createEntry(siteId, entryData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
