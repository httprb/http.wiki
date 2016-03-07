Use the `#basic_auth` method to perform [HTTP Basic Authentication](http://tools.ietf.org/html/rfc2617) using
a username and password:

```ruby
HTTP.basic_auth(:user => "user", :pass => "pass")
# <HTTP::Headers {"Authorization"=>"Basic dXNlcjpwYXNz"}>
```

You can pass a raw authorization header using the `#auth` method:

```ruby
HTTP.auth("Bearer VGhlIEhUVFAgR2VtLCBST0NLUw")
# <HTTP::Headers {"Authorization"=>"Bearer VGhlIEhUVFAgR2VtLCBST0NLUw"}>
```

Once you've added the desired authorization, make an HTTP request as usual:

```ruby
HTTP.basic_auth(:user => "user", :pass => "pass")
  .get("https://example.com")
```

### See Also

* [[Making Requests]]
* [[Headers]]
* [[Cookies]]