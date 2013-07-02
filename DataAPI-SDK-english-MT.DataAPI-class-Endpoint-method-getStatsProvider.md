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
    if (response.error.code === 404) {
      // The statistics provider is not readied for this site
    }
    else {
      // Handle error
    }
    return;
  }

  // response.id
});
```
