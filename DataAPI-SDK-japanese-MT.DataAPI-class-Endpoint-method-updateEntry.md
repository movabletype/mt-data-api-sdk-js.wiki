# updateEntry

Update an entry.
```text
PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id
```
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|entryId | Number &#124; Object &#124; Function | yes | Entry ID|
|entryData | Object &#124; HTMLFormElement | yes | A entry data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.updateEntry(siteId, entryId, entryData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
