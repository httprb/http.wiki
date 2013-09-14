Require the gem in your project:

require 'http'

And make a GET request:

```ruby
>> HTTP.get("http://www.google.com")
=> "<html><head><meta http-equiv=\"content-type\" content=..."
```

By default the response body is returned. However, we can obtain an HTTP::Response object by adding `#response` to the end of the request:

```ruby
>> HTTP.get("http://www.google.com").response
=> #<HTTP/1.0 200 OK @headers={"Content-Type"=>"text/html; charset=UTF-8", "Date"=>"Fri, ...>
```

Making POST requests is simple too. Want to POST a form?

```ruby
HTTP.post "http://example.com/resource", :form => {:foo => "42"}
```
Making GET requests with query string parameters is as simple.

```ruby
HTTP.get "http://example.com/resource", :params => {:foo => "bar"}
```

Want to POST with a specific body, JSON for instance?

```ruby
HTTP.post "http://example.com/resource", :body => JSON.dump(:foo => '42')
```

Or have it serialize JSON for you:

```ruby
HTTP.post "http://example.com/resource", :json => {:foo => '42'}
```
