# createReplyComment

Create a new reply comment.
```text
POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/comments/:comment_id/replies
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|entryId | Number &#124; Object &#124; Function |&#42;| Entry ID|
|commentId | Number &#124; Object &#124; Function |&#42;| Comment ID|
|commentData | Object &#124; HTMLFormElement |&#42;| A comment data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.createReplyComment(siteId, entryId, commentId, commentData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
