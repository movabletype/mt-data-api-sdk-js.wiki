# listPermissionsForUser

Retrieve a list of permissions for an user.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/users/:user_id/permissions <a href="https://github.com/movabletype/Documentation/wiki/data-api-permissions-list">Detail</a></pre></div>
 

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
api.listPermissionsForUser(userId, function(response) {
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
  fields: "undefined"
};
api.listPermissionsForUser(userId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
