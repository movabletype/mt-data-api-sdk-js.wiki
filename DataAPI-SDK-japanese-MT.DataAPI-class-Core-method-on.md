# on

Register callback to instance.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|key | String | yes | Event name|
|callback | Function | yes | Callback function|





## Example
```javascript
var callback = function() {
  // Do stuff
};
api.on(eventName, callback);
```

## See also

[[Events|DataAPI SDK japanese MT.DataAPI class#wiki-Events]]
