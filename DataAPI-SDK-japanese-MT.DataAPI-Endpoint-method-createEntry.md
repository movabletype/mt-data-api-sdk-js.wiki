# createEntry

Create a new entry.
```text
POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|entryData | Object &#124; HTMLFormElement |&#42;| A entry data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.createEntry(siteId, entryData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
