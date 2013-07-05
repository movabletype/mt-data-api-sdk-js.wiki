# createComment

Create a new comment.
```text
POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/comments
```
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|entryId | Number &#124; Object &#124; Function | yes | Entry ID|
|commentData | Object &#124; HTMLFormElement | yes | A comment data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.createComment(siteId, entryId, commentData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
