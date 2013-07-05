# on

Register global level callback.
The callback registered with this method is called by all the instances of DataAPI.
 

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
DataAPI.on(eventName, callback);
```

## See also

[[Events|DataAPI SDK japanese MT.DataAPI class#wiki-Events]]
