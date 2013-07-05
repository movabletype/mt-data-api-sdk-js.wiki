# listCommentsForEntry

Retrieve a list of comments for an entry.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/comments
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|entryId | Number &#124; Object &#124; Function |&#42;| Entry ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.listCommentsForEntry(siteId, entryId, function(response) {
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
  fields: "date,body,parent"
};
api.listCommentsForEntry(siteId, entryId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
