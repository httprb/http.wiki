# Logging

To write requests and responses to a logger, `use` the Logging feature:

```ruby
logger = Logger.new(STDOUT)
http = HTTP.use(logging: {logger: Logger.new(STDOUT)})

http.get("https://httpbin.org/get")
# I, [2018-08-16T16:33:58.261195 #1538]  INFO -- : > GET https://httpbin.org/get
# I, [2018-08-16T16:33:58.487195 #1538]  INFO -- : < 200 OK
```

Logging at the DEBUG level will log the full request & response headers and bodies.

# Instrumentation

For more advanced logging, or instrumentation in general, `use` the Instrumentation feature. It expects an ActiveSupport::Notifications-compatible instrumenter.

```ruby
ActiveSupport::Notifications.subscribe "request.http", -> (name, started, finished, id, payload) do
  puts "%0.2fms %s %s" % [finished - started, payload[:request].uri, payload[:response].status]
end

http = HTTP.use(:instrumentation, instrumenter: ActiveSupport::Notifications)
http.get("https://httpbin.org/get")
# => 0.34ms https://httpbin.org/get 200
```

You can customize the "namespace" used by the instrumenter:

```
HTTP.use(:instrumentation, instrumenter: ActiveSupport::Notifications, namespace: "my_http")
# Will emits a "request.my_http" event on requests.
```