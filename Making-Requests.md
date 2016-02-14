Require the gem in your project:

```ruby
require 'http'
```

And make a GET request:

```ruby
>> response = HTTP.get('https://www.google.com')
=> #<HTTP/1.0 200 OK @headers={"Content-Type"=>"text/html; charset=UTF-8", "Date"=>"Fri, ...>
```

We now have a `HTTP::Response` object for the given request. We can obtain the body by calling `#to_s` on it:

```ruby
>> response.to_s
=> "<html><head><meta http-equiv=\"content-type\" content=..."
```

Or get the response status code by calling `#code`:

```ruby
>> response.code
=> 200
```