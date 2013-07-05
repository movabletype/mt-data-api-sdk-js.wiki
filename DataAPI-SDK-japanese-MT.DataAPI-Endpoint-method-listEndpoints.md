# listEndpoints

Retrieve a list of endpoints.
```text
GET https://your-host/your-mt-api.cgi/v1/endpoints
```
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|params | Object | no| |
|params.includeComponents | String | no | Comma separated component IDs to retrieve|
|params.excludeComponents | String | no | Comma separated component IDs to exclude|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
Retrieve all endpoints.

```javascript
api.listEndpoints(function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // Do stuff
  }
});
```

Retrieve endpoints only from specified module.

```javascript
api.listEndpoints({
  includeComponents: "your-extension-module"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // Do stuff
  }
});
```

Retrieve all endpoints except for core.

```javascript
api.listEndpoints({
  excludeComponents: "core"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // Do stuff
  }
});
```
