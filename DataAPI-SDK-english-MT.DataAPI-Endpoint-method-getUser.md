# getUser

Retrieve an user.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/users/:user_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-users-get">Detail</a></pre></div>
 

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
api.getUser(userId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getUser(userId, {fields: "displayName,email,url,userpicUrl"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
