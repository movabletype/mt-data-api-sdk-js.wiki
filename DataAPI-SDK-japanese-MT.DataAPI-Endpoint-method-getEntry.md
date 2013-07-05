# getEntry

Retrieve an entry.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id
```
 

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
api.getEntry(siteId, entryId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getEntry(siteId, entryId, {fields: "title,permalink,date"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
