In order to have path helpers available in grape methods, add the following code:

```ruby
module Grape
  class Endpoint
    include Rails.application.routes.url_helpers
    default_url_options[:host] = ::Rails.application.routes.default_url_options[:host]
  end
end
```

and under `config/environments/development.rb` and all other environment files, add

```ruby
routes.default_url_options = { host: "local.dev.com", port: 3000 }
```