# publishEntries

Rebuild the static archives.
```text
GET https://your-host/your-mt-api.cgi/v1/publish/entries
```
 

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
    else {
      // Rebuilding index archives
    }
  }
  else if (response.status === 'Complete') {
    // Complete
  }
});
```
