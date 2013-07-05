# deleteComment

Delete a comment.
```text
DELETE https://your-host/your-mt-api.cgi/v1/sites/:site_id/comments/:comment_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |*| Site ID|
|commentId | Number &#124; Object &#124; Function |*| Comment ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.deleteComment(siteId, commentId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
