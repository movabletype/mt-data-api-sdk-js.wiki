# listStatsPageviewsForPath

Retrieve a list of pageviews stats for each path.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/stats/path/pageviews <a href="https://github.com/movabletype/Documentation/wiki/data-api-statistics-pageviewsforpath">Detail</a></pre></div>
 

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
api.listStatsPageviewsForPath(siteId, condition, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
