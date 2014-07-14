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
    default_url_options[:host] = ::Rails.application.routes.default_url_options[:host]
  end

  class Entity
    include MyAppGrapeEntitySetup
    cattr_accessor :default_url_options do
      { host: ::Rails.application.routes.default_url_options[:host] }
    end
  end
end

```

and under `config/environments/development.rb` and all other environment files, add

```ruby
routes.default_url_options = { host: "local.dev.com", port: 3000 }
```


## Rails 4 alternative way

Under `lib/api/extended_request.rb`

```ruby
module API

  require 'delegate'

  class ExtendedRequest < SimpleDelegator

    def symbolized_path_parameters
      ActiveSupport::Deprecation.warn(
          "`symbolized_path_parameters` is deprecated. Please use `path_parameters`"
      )
      path_parameters
    end

    # Returns a hash with the \parameters used to form the \path of the request.
    # Returned hash keys are strings:
    #
    # {'action' => 'my_action', 'controller' => 'my_controller'}
    def path_parameters
       {}
    end

    # Returns 'https://' if this is an SSL request and 'http://' otherwise.
    def protocol
      @protocol ||= ssl? ? 'https://' : 'http://'
    end

    # Returns the standard \port number for this request's protocol.
    def standard_port
      if ssl?
       443
      else
        80
      end
    end

    # Returns whether this request is using the standard port
    def standard_port?
      port == standard_port
    end

    # Returns a number \port suffix like 8080 if the \port number of this request
    # is not the default HTTP \port 80 or HTTPS \port 443.
    def optional_port
      standard_port? ? nil : port
    end
  end

end
```

Under `lib/api/routing_helper.rb`


```ruby
module API

  require 'delegate'

  class RoutingHelper < SimpleDelegator
    include ActionController::UrlFor
    include Rails.application.routes.url_helpers


    attr_accessor :request

    def initialize(controller)
      super
      self.request = API::ExtendedRequest.new(controller.request)
    end

  end
end
```

and under `config/initializers/grape.rb`, add

```ruby
require 'grape/endpoint'

module Grape
  class Endpoint
    def url_helper
      @url_helper ||= ::API::RoutingHelper.new(self)
    end
  end
end
```

If you'r using grape entity you can also add this to the initializer:

```ruby

require 'grape-entity'

module Grape  
  class Entity
    def url_helper
      options[:env]['api.endpoint'].url_helper
    end
  end
end

```

With this in place you can use the url helpers like this `url_helper.root_path` in you'r end point.



