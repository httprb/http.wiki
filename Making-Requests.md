Require the gem in your project:

```ruby
require 'http'
```

And make a GET request:

```ruby
>> HTTP.get('https://www.google.com').to_s
=> "<html><head>..."
```

The response body is returned. However, we can obtain an `HTTP::Response` object by removing `#to_s` to the end of the request:

```ruby
>> HTTP.get('https://www.google.com')
=> #<HTTP/1.0 200 OK @headers={"Content-Type"=>"text/html; charset=UTF-8", "Date"=>"Fri, ...>
```