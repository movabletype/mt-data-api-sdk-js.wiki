# updateComment

Update a comment.
```text
PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/comments/:comment_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|commentId | Number &#124; Object &#124; Function |&#42;| Comment ID|
|commentData | Object &#124; HTMLFormElement |&#42;| A comment data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.updateComment(siteId, commentId, commentData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
