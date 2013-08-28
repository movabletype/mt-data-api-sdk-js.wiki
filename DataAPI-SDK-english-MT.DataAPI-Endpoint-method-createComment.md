# createComment

Create a new comment.
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries/:entry_id/comments <a href="https://github.com/movabletype/Documentation/wiki/data-api-comments-insert">Detail</a></pre></div>
 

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
