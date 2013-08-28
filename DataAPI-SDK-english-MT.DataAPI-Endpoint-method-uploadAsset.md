# uploadAsset

Upload a file.
<div class="highlight"><pre>POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/assets/upload <a href="https://github.com/movabletype/Documentation/wiki/data-api-assets-upload">Detail</a></pre></div>
 

## Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function | yes | Site ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: Return a XMLHttpRequest object if request is sent
  via XMLHttpRequest. Return null if request is sent via IFRAME.

## Example
```javascript
var data = {
  file: getElementById("file-input").files[0], // File object
  path: "DIRECTORY",
  autoRenameIfExists: true,
  normalizeOrientation: true
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
```

Or

```javascript
var data = {
  file: getElementById("file-input"), // HTMLInputElement object
  path: "DIRECTORY",
  autoRenameIfExists: true,
  normalizeOrientation: true
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // Handle error
    return;
  }
 
  // Do stuff
});
```
