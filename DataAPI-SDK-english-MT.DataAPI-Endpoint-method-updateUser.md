# updateUser

Update an user.
<div class="highlight"><pre>PUT https://your-host/your-mt-api.cgi/v1/users/:user_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-users-update">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|userId | Number &#124; Object &#124; Function | yes | User ID|
|userData | Object &#124; HTMLFormElement | yes | A user data|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.updateUser(userId, userData, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
