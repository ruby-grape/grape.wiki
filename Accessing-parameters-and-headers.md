# Accessing parameters and headers

[Page History](https://github.com/intridea/grape/wiki/Accessing-parameters-and-headers/_history)
## Parameters

Parameters are available just like they would be in a Rails application - through the params hash object. This includes GET and POST parameters, along with any named parameters you specify in your route strings.

get do
  Article.order(params[:sort_by])
end
## Headers

Headers are available through the env hash object.

get do
  error! 'Unauthorized', 401 unless env['Secret-Password'] == 'swordfish'
  
  # ...
end
Caveat: Headers are stored a bit differently in env because the webserver / middleware reformats them. Here's an example for this:
curl -H "Secret-Password: foobar" http://domain.example/api/do_something

get do
  # this won't work because env['Secret-Password'] is nil
  error! 'Unauthorized', 401 unless env['Secret-Password'] == 'swordfish'
  
  # this works 
  error! 'Unauthorized', 401 unless env['HTTP_SECRET_PASSWORD'] == 'swordfish'
end
