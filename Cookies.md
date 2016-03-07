#### Passing cookies in requests

The `HTTP.cookies` option can be used to configure cookies for a given request:

```ruby
response = HTTP.cookies(:session_cookie => "dXNlcl9pZD0xO21hYz1iY2NlYT...").get("https://www.example.com")
```

#### Cookie jars between requests

This gem uses the [sparklemotion/http-cookie](https://github.com/sparklemotion/http-cookie) library to provide `HTTP::Cookie` and `HTTP::CookieJar` classes. To obtain the cookie jar for a given response, call the `#cookies` method:

```ruby
>> response = HTTP.get("https://www.google.com")
 => #<HTTP::Response/1.1 200 OK [...]>
>> response.cookies
 => #<HTTP::CookieJar:0x007fe48c245a40 @jar={"google.com"=>{"/"=>{"NID"=>#<HTTP::Cookie:name="NID", value="77=MhhSY6nnIUwA[...]">>
```

### See also

* [[Making Requests]]
* [[Headers]]
* [[Passing Parameters]]
* [[Response Handling]]