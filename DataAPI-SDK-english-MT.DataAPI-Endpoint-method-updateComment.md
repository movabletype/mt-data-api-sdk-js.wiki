# updateComment

Update a comment.
```text
PUT https://your-host/your-mt-api.cgi/v1/sites/:site_id/comments/:comment_id
```
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|commentId | Number &#124; Object &#124; Function | yes | Comment ID|
|commentData | Object &#124; HTMLFormElement | yes | A comment data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.updateComment(siteId, commentId, commentData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
