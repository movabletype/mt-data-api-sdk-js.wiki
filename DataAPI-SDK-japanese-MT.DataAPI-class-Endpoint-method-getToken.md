# getToken

Get a new access token related to current session.
```text
POST https://your-host/your-mt-api.cgi/v1/token
```
 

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
