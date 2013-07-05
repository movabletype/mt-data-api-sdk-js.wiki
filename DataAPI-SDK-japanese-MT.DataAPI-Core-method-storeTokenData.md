# storeTokenData

Store token data via current session store.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|tokenData | Object |&#42;| The token data|
|tokenData.accessToken | String |&#42;| access token|
|tokenData.expiresIn | String |&#42;| The number of seconds
    until access token becomes invalid|
|tokenData.sessionId | String |&#42;|[optional] session ID|





## 例
```javascript
api.authenticate(credential, function(response) {
  if (! response.error) {
    api.storeTokenData(response);
  }
});
```
