# publishEntries

Rebuild the static archives.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/publish/entries <a href="https://github.com/movabletype/Documentation/wiki/data-api-publish-entries">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|params | Object | yes | Options |
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.publishEntries({ids: "1,2,3"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  if (response.status === 'Rebuilding') {
    if (response.restIds) {
      // Rebuilding individual archives
    }
    else {
      // Rebuilding index archives
    }
  }
  else if (response.status === 'Complete') {
    // Complete
  }
});
```
