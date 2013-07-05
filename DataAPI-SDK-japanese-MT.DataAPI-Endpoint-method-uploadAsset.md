# uploadAsset

Upload a file.
```text
POST https://your-host/your-mt-api.cgi/v1/sites/:site_id/assets/upload
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|siteId | Number &#124; Object &#124; Function |&#42;| Site ID|
|callback | Function | no| |



## Returns
XMLHttpRequest: Return a XMLHttpRequest object if request is sent
  via XMLHttpRequest. Return null if request is sent via IFRAME.

## 例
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
