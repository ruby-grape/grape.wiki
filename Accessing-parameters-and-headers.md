## Parameters

Parameters are available just like they would be in a Rails application - through the `params` hash object. This include `GET` and `POST` parameters, along with any named parameters you specify in your route strings.

```ruby
  get do
    Article.order(params[:sort_by])
  end
```

## Headers

Headers are available through the `env` hash object.

```ruby
  get do
    error! 'Unauthorized', 401 unless env['Secret-Password'] == 'swordfish'
    
    # ...
  end
```
