# authorizationRequired

## Event parameters
| Name | Type | Description |
|:-----|:-----|:------------|
|response|Object|A response object|
|response.code|Number|The HTTP response code|
|response.message|String|The error message|

## Example
```javascript
api.on("authorizationRequired", function(response) {
  // You will return to current URL after authorization succeeded.
  location.href = api.getAuthorizationUrl(location.href);
});
```