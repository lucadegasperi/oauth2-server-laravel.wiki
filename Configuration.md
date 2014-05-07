The file in ```app/config/packages/lucadegasperi/oauth2-server-laravel/oauth2.php``` contains plenty of options you can use to configure your OAuth 2.0 server implementation to suit the needs of your business. Here's the explanation for them.

### ```grant_types```
options: ```array```

An array of grant types supported by the authorization server to obtain an access token. See [Issuing access tokens](https://github.com/lucadegasperi/oauth2-server-laravel/wiki/Issuing-access-tokens) for how to configure and use the different grant types

### ```state_param```
options: ```true``` or ```false```

default: ```false```

If this option is true, each request to the authorization server should contain a ```&state=random_string``` param. The state parameter is an additional security measure and the authorization server will reply back to your request with a response containing the same state param you passed. If the state param between the request and response doesn't match, the authorization server might have been compromised.

### ```scope_param```
options: ```true``` or ```false```

default: ```false```


### ```scope_delimiter```
options: ```string```

default ```','```



### ```default_scope```
options: ```string``` or ```null```

default: ```null```



