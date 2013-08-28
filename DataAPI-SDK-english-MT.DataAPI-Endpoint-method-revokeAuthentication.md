# revokeAuthentication

Invalidate current session. This is like logout.
<div class="highlight"><pre>DELETE https://your-host/your-mt-api.cgi/v1/authentication <a href="https://github.com/movabletype/Documentation/wiki/data-api-authentication-revokeauthentication">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.revokeAuthentication(function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
