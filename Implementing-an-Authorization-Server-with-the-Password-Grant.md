1. To enable this grant add the following to the ```app/config/lucadegasperi/oauth2-server-laravel/oauth2.php``` configuration file.
> ```php
> 'grant_types' => [
>     'password' => [
>         'class' => '\League\OAuth2\Server\Grant\PasswordGrant',
>         'callback' => function($username, $password) {
>             // return an user ID if valid, otherwise return false
>         },
>         'access_token_ttl' => 3600
>     ]
> ]
> ```


2. Next add a sample ```client``` to the ```oauth_clients``` table.  
// 


3. Finally set up a route to respond to the incoming access token requests.

> ```php
> Route::post('oauth/access_token', function() {
>     return Response::json(Authorizer::issueAccessToken());
> });
> ```