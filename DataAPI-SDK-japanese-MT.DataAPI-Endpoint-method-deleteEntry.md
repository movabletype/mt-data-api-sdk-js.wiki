# deleteEntry

Delete an entry.
```text
DELETE https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|entryId | Number &#124; Object &#124; Function |&#42;| Entry ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.deleteEntry(siteId, entryId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
