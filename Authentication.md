## Basic Auth

Your config.ru could look something like this:

```ruby
use Grape::Middleware::Auth::Basic do |user, password|
  user == 'foo' && password == 'bar'
end
run MyApp::API
```