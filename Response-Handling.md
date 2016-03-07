When we make an HTTP request, we obtain an `HTTP::Response` object:

```ruby
>> response = HTTP.get('https://www.google.com')
=> #<HTTP/1.0 200 OK @headers={"Content-Type"=>"text/html; charset=UTF-8", "Date"=>"Fri, ...>
```

There are several methods of interest we can call on the response (see also the [YARD documentation](http://www.rubydoc.info/gems/http/HTTP/Response)):

* **#code**: (returns `Fixnum`) the HTTP status code of the response
* **#body**: (returns `HTTP::Body`) an object representing the body. Can be used for streaming
* **#to_s**: (returns `String`) quickly obtain the response body as a string
* **#cookies**: (returns `HTTP::CookieJar`) a cookie jar containing all of the response cookies for a request