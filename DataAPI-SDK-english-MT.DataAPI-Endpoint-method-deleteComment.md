# deleteComment

Delete a comment.
<div class="highlight"><pre>DELETE https://your-host/your-mt-api.cgi/v1/sites/:site_id/comments/:comment_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-comments-delete">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|commentId | Number &#124; Object &#124; Function | yes | Comment ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.deleteComment(siteId, commentId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
