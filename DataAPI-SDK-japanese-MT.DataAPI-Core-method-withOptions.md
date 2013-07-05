# withOptions

Execute function with specified options.
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|option | Option |&#42;| Option to overwrite|
|func | Function |&#42;| Function to execute|



## Returns
: Return value of specified func

## 例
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
