# registerFormat

Register formats that serialize data.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|key | String | yes | Format name|
|spec | Object | yes | Format spec|
|spec.fileExtension | String | yes | Extension|
|spec.mimeType | String | yes | MIME type|
|spec.serialize | String | yes||
|spec.unserialize | String | yes||





## Example
```javascript
DataAPI.registerFormat("json", {
  fileExtension: 'json',
  mimeType: 'application/json',
  serialize: function() {
      return JSON.stringify.apply(JSON, arguments);
  },
  unserialize: function() {
      return JSON.parse.apply(JSON, arguments);
  }
});
```
