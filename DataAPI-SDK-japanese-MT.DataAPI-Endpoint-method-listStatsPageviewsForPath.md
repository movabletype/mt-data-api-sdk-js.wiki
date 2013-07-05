# listStatsPageviewsForPath

Retrieve a list of pageviews stats for each path.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/stats/path/pageviews
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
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
