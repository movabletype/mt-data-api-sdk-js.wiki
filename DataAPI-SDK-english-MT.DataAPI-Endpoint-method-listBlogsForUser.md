# listBlogsForUser

Retrieve a list of blogs for an user.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/users/:user_id/sites <a href="https://github.com/movabletype/Documentation/wiki/data-api-blogs-listbyuser">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function | yes | User ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.listBlogsForUser(userId, function(response) {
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
  includeIds: "1,2,3,4",
  fields: "name,description,url,archiveUrl"
};
api.listBlogsForUser(userId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
