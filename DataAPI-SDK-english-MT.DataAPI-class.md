The MT.DataAPI is a client class for accessing to the Movable Type DataAPI.

# Index
* [[Basic usage|DataAPI SDK english MT.DataAPI class#basic usage]]
* [[Constructor|DataAPI SDK english MT.DataAPI class#constructor]]
* [[Static methods|DataAPI SDK english MT.DataAPI class#static methods]]
* [[Instance methods|DataAPI SDK english MT.DataAPI class#instance methods]]
    * [[Core|DataAPI SDK english MT.DataAPI class#core methods]]
    * [[Endpoint|DataAPI SDK english MT.DataAPI class#endpoint methods]]
        * [[Overview|DataAPI SDK english MT.DataAPI class#endpoint methods - overview]]
        * [[Entry|DataAPI SDK english MT.DataAPI class#endpoint methods - entry]]
* [[Events|DataAPI SDK english MT.DataAPI class#events]]

# Basic usage

## Fetch public data

You can fetch public data (e.g. published entry), without authorization.

```javascript
var api = new DataAPI({
  baseUrl:  "https://your-host/your-mt-api.cgi",
  clientId: "your-client-id"
});

api.listEntries(siteId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  for (var i = 0; i < response.items; i++) {
      var entry = response.items[i];
      // Render an entry
  }
});
```

## Fetch private data

You can fetch private data, with authorization.

```javascript
var api = new DataAPI({
  baseUrl:  "https://your-host/your-mt-api.cgi",
  clientId: "your-client-id"
});

api.on("authorizationRequired", function(response) {
  // You will return to current URL after authorization succeeded.
  location.href = api.getAuthorizationUrl(location.href);
});

// This request requires authorization.
// If not authorized yet, a DataAPI object triggers the "authorizationRequired" event.
api.getUser('me', function(response) {
    // Render user data
});

api.listEntries(siteId, {status: 'Draft'}, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Fetched a list of drafts if you have a permission reading these.
  for (var i = 0; i < response.items; i++) {
      var entry = response.items[i];
      // Render an entry
  }
});
```

# Constructor

# Static methods

# Instance methods

## Core methods

## Endpoint methods

### Endpoint methods - Overview

#### Method paramaters

You can pass a method parameter by various format.

##### By the number

```javascript
var siteId = 1;
api.listEntries(siteId, function(response) {
  // Do stuff
});
```

##### By the object

```javascript
var site = {
  id: 1
};
api.listEntries(site, function(response) {
  // Do stuff
});
```

##### By the function

```javascript
var siteId = function() { return 1 };
api.listEntries(siteId, function(response) {
  // Do stuff
});
```

##### By the function through the object

```javascript
var site = {
  id: function() { return 1 }
};
api.listEntries(site, function(response) {
  // Do stuff
});
```

#### Query parameters and request body

You can pass query parameters and request body by various format.

##### By the string

```javascript
var query = 'search=QUERY';
api.listEntries(site, query, function(response) {
  // Do stuff
});
```

##### By the object

```javascript
var query = {
  search: 'QUERY'
};
api.listEntries(site, query, function(response) {
  // Do stuff
});
```

##### By the HTMLFormElement object

```html
<form id="search-form">
  <input type="text" name="search" />
</form>
<script type="text/javascript">
var query = document.getElementById('search-form');
api.listEntries(site, query, function(response) {
  // Do stuff
});
</script>
```

##### By the FormData object

```javascript
// This code requires that your browser had implemented FormData.
var query = new FormData();
query.append('search', 'query');
api.listEntries(site, query, function(response) {
  // Do stuff
});
```

#### Resource in request body

You can pass a resource to create or update by various format.

##### By the object

```javascript
// The resource data does not require strictness.
// Requires only values you want to create or to update.
// Allows including Unnecessary value.
var data = {
  title: 'TITLE',
  body: 'BODY'
};
api.updateEntry(site, entryId, data, function(response) {
  // Do stuff
});
```

Or, you can simplly pass the data that had been retrieved from API.

```javascript
api.getEntry(site, entryId, function(entry) {
  entry.title = 'UPDATED TITLE';
  api.updateEntry(site, entryId, entry, function(response) {
    // Do stuff
  });
});
```

##### By the HTMLFormElement

```html
<form id="entry-form">
  <input type="text" name="title" />
  <textarea name="body" />
</form>
<script type="text/javascript">
var data = document.getElementById('entry-form');
api.createEntry(site, data, function(response) {
  // Do stuff
});
</script>
```

#### Send a file

You can pass a file by various format.

However, you must not forget that in every way, you can not open file selection using JavaScript in IE. The following code makes a security error in IE.

```html
<form>
  <input type="file" name="file" id="file" />
</form>
<a href="#" id="select-file">Select file</a>
<script type="text/javascript">
document.getElementById("select-file").onclick = function() {
  getElementById("file").click();
  return false;
};

var data = {
  file: getElementById("file").files[0],
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
</script>
```

You should rewrite these cases as follows.

```html
<form>
  <input type="file" name="file" id="file" />
</form>
<label for="file">Select file</label>
<script type="text/javascript">
var data = {
  file: getElementById("file").files[0],
};
api.uploadAsset(siteId, data, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
</script>
```

##### By the File object

```javascript
var data = {
  file: getElementById('file-input').files[0]
};
api.uploadAsset(siteId, data, function(response) {
  // Do stuff
});
```

##### By the HTMLInputElement

```javascript
var data = {
  file: getElementById('file-input')
};
api.uploadAsset(siteId, data, function(response) {
  // Do stuff
});
```

##### By the HTMLFormElement

```html
<form id="asset-form">
  <input type="file" name="file" />
</form>
<script type="text/javascript">
var data = document.getElementById('asset-form');
api.createEntry(site, data, function(response) {
  // Do stuff
});
</script>
```

#### Response object

##### When succeeded

```javascript
api.createEntry(site, data, function(response) {
  console.log(response); // Response data
});
```

##### When error

```javascript
api.createEntry(site, data, function(response) {
  if (response.error) {
    console.log(response.error.code);    // The HTTP response code
    console.log(response.error.message); // The error message
    console.log(response.error.data);    // If current error has some optional data
  }
});
```

### Endpoint methods - Entry

#### listEntries

Retrieve a list of entries.
```text
GET https://your-host/your-mt-api.cgi/v1/sites/:site_id/entries
```

##### Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
| siteId   | Number &#124; Object &#124; Function | yes | Site ID |
| params   | Object                       | no | Options |
| callback | Function                     | no |         |

##### Returns
A XMLHttpRequest object

##### Example
```javascript
api.listEntries(siteId, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
````

Or

```javascript
var params = {
  search: "QUERY",
  searchFields: "title,body",
  fields: "title,permalink,date"
};
api.listEntries(siteId, params, function(response) {
  if (response.error) {
    // Handle error
    return;
  }

  // Do stuff
});
````


#### listEndpoints

Retrieve a list of endpoints.
```text
GET https://your-host/your-mt-api.cgi/v1/endpoints
```

##### Parameters
| Name | Type | Required | Description |
|:-----|:-----|:--------:|:------------|
| params | Object | no | |
| params.includeComponents | String | no | Comma separated component IDs to retrieve |
| params.excludeComponents | String | no | Comma separated component IDs to exclude |
| callback          | Function | no | |

##### Returns
A XMLHttpRequest object

##### Example

Retrieve all endpoints.

```javascript
api.listEndpoints(function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // Do stuff
  }
});
```

Retrieve endpoints only from specified module.

```javascript
api.listEndpoints({
  includeComponents: "your-extension-module"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // Do stuff
  }
});
```

Retrieve all endpoints except for core.

```javascript
api.listEndpoints({
  excludeComponents: "core"
}, function(response) {
  for (var i = 0; i < response.items; i++) {
    var endpoint = response.items[i];
    // Do stuff
  }
});
```


# Events
