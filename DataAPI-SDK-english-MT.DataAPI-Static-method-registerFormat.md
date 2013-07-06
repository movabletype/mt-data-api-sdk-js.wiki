# registerFormat

Register formats that serialize data.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|key | String | yes | Format name|
|spec | Object | yes | |
|spec.fileExtension | String | yes | Extension|
|spec.mimeType | String | yes | MIME type|
|spec.serialize | String | yes| Serializing method |
|spec.unserialize | String | yes| Unserializing method |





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
