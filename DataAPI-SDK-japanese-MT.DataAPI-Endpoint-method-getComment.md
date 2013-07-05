# getComment

Retrieve a comment.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/comments/:comment_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|commentId | Number &#124; Object &#124; Function |&#42;| Comment ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.getComment(siteId, commentId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getComment(siteId, commentId, {fields: "date,body,parent"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
