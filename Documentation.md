# Installation

### Install with [gibson]()

### Install with [AssetLib]()

### Install manually

# Requests

So you’re probably wondering how using Unirest makes creating requests in GDScript easier, here is a basic POST request that will explain everything:
```gdscript
var request: PostRequest = Unirest.post("http://localhost/post") \
      .header("accept", "application/json") \
      .query_string("apiKey", "123") \
      .field("parameter", "value") \
      .field("firstname", "Gary") \
      .as_json();
```
Requests are made when `as_[type]()` is invoked, possible types include `Json`, `String`, `Object`, `Empty` and `File`.

### Route Parameters

Sometimes you want to add dynamic parameters in the URL, you can easily do that by adding a placeholder in the URL, and then by setting the route parameters with the `route_param()` function, like:

```gdscript
var request: GetRequest = Unirest.get("http://localhost/{fruit}") \
     .route_param("fruit", "apple") \
     .as_string();

# Results in `http://localhost/apple`
```

The placeholder `{fruit}` will be replaced with `apple`.

The placeholder’s format is as easy as wrapping in curly braces: `{custom_name}`

All param values will be URL-Encoded for you