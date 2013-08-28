# revokeToken

Invalidate current access token. This is not logout. If the browser has active session ID, new access token can be obtained easily.

if you want to invalidate current session (like doing logout), you should call [[revokeAuthentication|DataAPI SDK english MT.DataAPI Endpoint method revokeAuthentication]].
<div class="highlight"><pre>DELETE https://your-host/your-mt-api.cgi/v1/token <a href="https://github.com/movabletype/Documentation/wiki/data-api-authentication-revoketoken">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.revokeToken(function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
