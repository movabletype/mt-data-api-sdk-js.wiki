# createEntry

Create a new entry.
```text
POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries
```
 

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
