# revokeToken

Invalidate current access token. This is not logout. If the browser has active session ID, new access token can be obtained easily.

if you want to invalidate current session (like doing logout), you should call [[revokeauthentication|dataapi sdk japanese mt.dataapi endpoint method revokeauthentication]].
```text
DELETE https://your-host/your-mt-api.cgi/v1/token
```
 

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
