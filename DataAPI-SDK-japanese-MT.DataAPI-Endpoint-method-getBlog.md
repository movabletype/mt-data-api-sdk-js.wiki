# getBlog

Retrieve a blog.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:blog_id
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|blogId | Number &#124; Object &#124; Function |&#42;| Blog ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## 例
```javascript
api.getBlog(blogId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
api.getBlog(blogId, {fields: "name,description,url,archiveUrl"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```
