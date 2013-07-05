# listCategories

Retrieve a list of categories.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/categories
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.listCategories(siteId, function(response) {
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
  fields: "label,description,parent"
};
api.listCategories(siteId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
