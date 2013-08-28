# listStatsVisitsForPath

Retrieve a list of visits stats for each path.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/stats/path/visits <a href="https://github.com/movabletype/Documentation/wiki/data-api-statistics-visitsforpath">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
var condition = {
  startDate: '2013-01-01',
  endDate:   '2013-01-31',
  path:      '/' // optional
};
api.listStatsVisitsForPath(siteId, condition, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
