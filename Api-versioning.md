# API Versioning

There are currently two ways in which clients can reach your API's endpoints:

## :header
    version 'v1', :using => :header

Using this versioning strategy, clients should pass the desired version in the HTTP Accept head.

   <tt>curl -H Accept=application/vnd.twitter-v1+json http://localhost:9292/statuses/public_timeline</tt>

## :path
    version 'v1', :using => :path

Using this versioning strategy, clients should pass the desired version in the URL.

   <tt>curl -H http://localhost:9292/v1/statuses/public_timeline</tt>
