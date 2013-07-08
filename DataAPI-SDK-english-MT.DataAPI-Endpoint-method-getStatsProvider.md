# getStatsProvider

Retrieve a stats provider.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/stats/provider
```
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.getStatsProvider(siteId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  if (! response.id) {
    // The statistics provider is not readied for this site
    return;
  }

  // response.id
});
```
