# revokeAuthentication

Invalidate current session. This is like logout.
```text
DELETE https://your-host/your-mt-api.cgi/v1/authentication
```
 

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
