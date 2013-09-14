Want to make multiple requests in parallel like you can with the Typhoeus gem? Want to do it from a single thread? And do you want to avoid callback hell?

You can use Celluloid::IO, an evented programming library for Ruby, to accomplish this by leveraging the HTTP Gem's dependency injection APIs.

Here is how to write a single-threaded parallel HTTP fetcher using the HTTP Gem:

[Taken from examples/parallel_requests_with_celluloid.rb](https://github.com/tarcieri/http/blob/master/examples/parallel_requests_with_celluloid.rb)

```ruby
require 'celluloid/io'
require 'http'

class HttpFetcher
  include Celluloid::IO

  def fetch(url)
    # Note: For SSL support specify:
    # ssl_socket_class: Celluloid::IO::SSLSocket
    HTTP.get(url, socket_class: Celluloid::IO::TCPSocket).response
  end
end

fetcher = HttpFetcher.new

urls = %w(http://www.ruby-lang.org/ http://www.rubygems.org/ http://celluloid.io/)

# Kick off a bunch of future calls to HttpFetcher to grab the URLs in parallel
futures = urls.map { |u| [u, fetcher.future.fetch(u)] }

# Consume the results as they come in
futures.each do |url, future|
  # Wait for HttpFetcher#fetch to complete for this request
  response = future.value
  puts "*** Got #{url}: #{response.inspect}\n\n"
end
```

Running the example will return the results as they arrive:

```
$ ruby parallel_requests_with_celluloid.rb
*** Got http://www.ruby-lang.org/: #<HTTP/1.1 301 Moved Permanently @headers={"Server"=>"nginx/1.2.1", "Date"=>"Sat, 14 Sep 2013 18:53:24 GMT", "Content-Type"=>"text/html", "Content-Length"=>"184", "Connection"=>"keep-alive", "Location"=>"https://www.ruby-lang.org/"}>

*** Got http://www.rubygems.org/: #<HTTP/1.1 301 Moved Permanently @headers={"Server"=>"nginx", "Date"=>"Sat, 14 Sep 2013 18:53:25 GMT", "Content-Type"=>"text/html;charset=utf-8", "Content-Length"=>"0", "Connection"=>"keep-alive", "Status"=>"301 Moved Permanently", "Location"=>"http://rubygems.org/", "X-Xss-Protection"=>"1; mode=block", "X-Content-Type-Options"=>"nosniff", "X-Frame-Options"=>"SAMEORIGIN", "X-Ua-Compatible"=>["IE=Edge,chrome=1", "IE=Edge,chrome=1"], "Cache-Control"=>"no-cache", "Set-Cookie"=>"remember_token=; path=/; expires=Sun, 14-Sep-2014 18:53:25 GMT; secure", "X-Request-Id"=>"87803e4fd901ee52eb945fc21fdf654a", "X-Runtime"=>"0.003476", "X-Rack-Cache"=>"miss"}>

*** Got http://celluloid.io/: #<HTTP/1.1 200 OK @headers={"Server"=>"GitHub.com", "Date"=>"Sat, 14 Sep 2013 18:53:25 GMT", "Content-Type"=>"text/html", "Connection"=>"keep-alive", "Content-Length"=>"6066", "Last-Modified"=>"Thu, 04 Jul 2013 16:58:34 GMT", "Expires"=>"Sat, 14 Sep 2013 19:03:25 GMT", "Cache-Control"=>"max-age=600", "Vary"=>["Accept-Encoding", "Accept-Encoding"], "Accept-Ranges"=>"bytes"}>
```