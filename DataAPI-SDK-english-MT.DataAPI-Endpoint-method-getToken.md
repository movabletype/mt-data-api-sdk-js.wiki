# getToken

Get a new access token related to current session.
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/token <a href="https://github.com/movabletype/Documentation/wiki/data-api-authentication-token">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
```javascript
api.getToken(function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
