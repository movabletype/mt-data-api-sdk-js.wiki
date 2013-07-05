# storeTokenData

Store token data via current session store.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|tokenData | Object | yes | The token data|
|tokenData.accessToken | String | yes | access token|
|tokenData.expiresIn | String | yes | The number of seconds
    until access token becomes invalid|
|tokenData.sessionId | String | yes|[optional] session ID|





## Example
```javascript
api.authenticate(credential, function(response) {
  if (! response.error) {
    api.storeTokenData(response);
  }
});
```
