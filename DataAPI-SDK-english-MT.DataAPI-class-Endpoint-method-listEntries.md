# listEntries

Retrieve a list of entries.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries
```

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
| siteId   | Number &#124; Object &#124; Function | yes | Site ID |
| params   | Object                       | no | Options |
| callback | Function                     | no |         |

## Returns
A XMLHttpRequest object

## Example
```javascript
api.listEntries(siteId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
var params = {
  search: "QUERY",
  searchFields: "title,body",
  fields: "title,permalink,date"
};
api.listEntries(siteId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
