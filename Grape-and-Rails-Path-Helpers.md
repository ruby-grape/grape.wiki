In order to have path helpers available in grape methods, add the following code to an initializer, `config/initializers/grape.rb`:

```ruby
module MyAppGrapeEntitySetup
  extend ActiveSupport::Concern

  module ClassMethods
    include Rails.application.routes.url_helpers
  end
end

module Grape
  class Endpoint
    include Rails.application.routes.url_helpers
    default_url_options[:host] = ::Rails.application.config.action_mailer.default_url_options[:host]
  end

  class Entity
    include MyAppGrapeEntitySetup
    cattr_accessor :default_url_options do
      { host: ::Rails.application.config.action_mailer.default_url_options[:host] }
    end
  end
end

```

and under `config/environments/development.rb` and all other environment files, add

```ruby
routes.default_url_options = { host: "local.dev.com", port: 3000 }
```