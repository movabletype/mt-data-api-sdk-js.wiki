# withOptions

Execute function with specified options.
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|option | Option | yes | Option to overwrite|
|func | Function | yes | Function to execute|



## Returns
: Return value of specified func

## Example
```javascript
// The DataAPI object is created with {async: true}
api.withOptions({async: false}, function() {
  api.listEntries(1, function() {
    // This is executed synchronously
  });
});
api.listEntries(1, function() {
  // This is executed asynchronously
});
```
