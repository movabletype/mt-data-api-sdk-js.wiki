# getComment

Retrieve a comment.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/comments/:comment_id
```
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|commentId | Number &#124; Object &#124; Function | yes | Comment ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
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
