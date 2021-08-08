In some cases, when you encountered a URI with Unicode characters,
HTTP.rb erroneously sending a faulty request that results in 404 NotFound responses, although the page looks fine in other clients; it was due to bugs in the underlying URI handling library.

You can try disabling the URI normalization feature.

By changing your request from
~~~ruby
::HTTP.get('https://th.wiktionary.org/wiki/%E0%B8%84%E0%B8%B3')
~~~
to
~~~ruby
::HTTP.use({
  normalize_uri: {
    normalizer: ->(uri) { HTTP::URI.parse(uri) },
  },
}).get(
  'https://th.wiktionary.org/wiki/%E0%B8%84%E0%B8%B3'
)
~~~
