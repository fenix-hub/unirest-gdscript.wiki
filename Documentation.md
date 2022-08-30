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
      .as_json()
```
Requests are made when `as_[type]()` is invoked, possible types include `Json`, `String`, `Object`, `Empty` and `File`.

### Route Parameters

Sometimes you want to add dynamic parameters in the URL, you can easily do that by adding a placeholder in the URL, and then by setting the route parameters with the `route_param()` function, like:

```gdscript
var request: GetRequest = Unirest.get("http://localhost/{fruit}") \
     .route_param("fruit", "apple") \
     .as_string()

# Results in `http://localhost/apple`
```

The placeholder `{fruit}` will be replaced with `apple`.

The placeholder’s format is as easy as wrapping in curly braces: `{custom_name}`

All param values will be URL-Encoded for you

### Default Base URLs

You can configure a default base URL to be used for all requests that do not contain a full URL.

This configuration will result in a GET to “http://homestar.com/runner”

```gdscript
Unirest.config().default_base_url = "http://homestar.com"

Unirest.get("/runner").as_string()
```

### Query Parameters

Query-string params can be built up one by one

```gdscript
Unirest.get("http://localhost") \
  .query_string("fruit", "apple") \
  .query_string("droid", "R2D2") \
  .as_string()

# Results in "http://localhost?fruit=apple&droid=R2D2"
```

Again all param values will be URL-Encoded.

You can also pass in query strings as arrays and maps:

```gdscript
Unirest.get("http://localhost") \
  .query_string("fruit", ["apple", "orange"]) \
  .as_string()

# Results in "http://localhost?fruit=apple&fruit=orange"
```

## Headers

Request headers can be added with the header method.

```gdscript
Unirest.get("http://localhost")
  .header("Accept", "application/json")
  .header("x-custom-header", "hello")
  .as_string()
```

### Basic Authentication

Unirest exposes a shortcut for doing basic auth when you need to. Unirest handles the Base64 encoding part. Please make sure you are always doing this over HTTPS!

```gdscript
Unirest.get("http://localhost") \
  .basic_auth("user", "password1!") \
  .as_string()

# this adds the header "Authorization: Basic dXNlcjpwYXNzd29yZDEh"
```

### Bearer Authentication

In addition to the `Basic` authentication, it is also possible to do bearer auth with a JWT or an Api Token.

```gdscript
Unirest.get("http://localhost") \
  .bearer_auth("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...") \
  .as_string()

# this adds the header "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

## Body Data

### Entity Bodies

You can post entity objects as the full body easily. This is the default behavior of most REST services.

Unless you specify otherwise the default `Content-Type` is `text/plain; charset=UTF-8`

```gdscript
Unirest.post("http://localhost") \
  .body("This is the entire body") \
  .as_empty()
```

You can also post as a `Object` that is written as a GDScript ![inner class](https://docs.godotengine.org/en/3.5/tutorials/scripting/gdscript/gdscript_basics.html#inner-classes) or a script extending `Object` class. Unirest comes with a default mapper that will serialize to json (a GDScript `Dictionary`).

```gdscript
class SomeObject:
  var mykey: String  
  
  func _init(_mykey: String) -> void:
    self.mykey = mykey


Unirest.post("http://localhost") \
  .header("Content-Type", "application/json") \
  .body(SomeObject.new("value")) \
  .as_empty()

# This will use the default mapper to serialize the object into JSON (Dictionary).
```