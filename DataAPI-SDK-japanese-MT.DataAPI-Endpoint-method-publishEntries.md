# publishEntries

静的アーカイブを再構築します
```text
GET https://your-host/your-mt-api.cgi/v1/publish/entries
```
 

## パラメータ
| パラメータ名 | タイプ | 必須 | 説明 |
|:-----|:-----|:--------:|:------------|
|params | Object | * | オプション |
|callback | Function | | |



## 戻り値
XMLHttpRequest: XMLHttpRequestオブジェクト

## 例
```javascript
api.publishEntries({ids: "1,2,3"}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  if (response.status === 'Rebuilding') {
    if (response.restIds) {
      // Rebuilding individual archives
    else {
      // Rebuilding index archives
    }
  }
  else if (response.status === 'Complete') {
    // Complete
  }
});
```
