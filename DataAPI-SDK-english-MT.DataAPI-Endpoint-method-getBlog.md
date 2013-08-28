# getBlog

Retrieve a blog.
<div class="highlight"><pre>GET https://your-host/your-mt-api.cgi/v1/sites/:blog_id <a href="https://github.com/movabletype/Documentation/wiki/data-api-blogs-get">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|blogId | Number &#124; Object &#124; Function | yes | Blog ID|
|params | Object | no | Options|
|callback | Function | no| |



## Returns
XMLHttpRequest: A XMLHttpRequest object

## Example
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
