1. To enable this grant add the following to the ```app/config/lucadegasperi/oauth2-server-laravel/oauth2.php``` configuration file
> ```php
> 'grant_types' => [
>     'authorization_code' => [
>         'class' => '\League\OAuth2\Server\Grant\AuthCodeGrant',
>         'access_token_ttl' => 3600,
>         'auth_code_ttl'   => 3600
>     ]
> ]
> ```


2. Set up a route to respond to the incoming auth code requests
> ```php
> Route::get('oauth/authorize', ['middleware' => ['check-authorization-params', 'auth'], function() {
>     // display a form where the user can authorize the client to access it's data
>     return View::make('oauth/authorization-form', Authorizer::getAuthCodeRequestParams());
> }]);
> ```
**Note:** The form you submit should preserve the query string.

3. Set up a route to respond to the form being posted
> ```php
> Route::post('oauth/authorize', ['middleware' => ['csrf', 'check-authorization-params', 'auth'], function() {
> 
>     $params['user_id'] = Auth::user()->id;
>
>     $redirectUri = '';
> 
>     // if the user has allowed the client to access its data, redirect back to the client with an auth code
>     if (Input::get('approve') !== null) {
>         $redirectUri = Authorizer::issueAuthCode('user', $params['user_id'], $params);
>     }
>     
>     // if the user has denied the client to access its data, redirect back to the client with an error message
>     if (Input::get('deny') !== null) {
>         $redirectUri = Authorizer::authCodeRequestDeniedRedirectUri();
>     }
>
>     return Redirect::to($redirectUri);
> }]);
> ```

4. Add a route to respond to the access token requests
> ```php
> Route::post('oauth/access_token', function() {
>     return Response::json(Authorizer::issueAccessToken());
> });
> ```

5. Next add a sample ```client``` to the ```oauth_clients``` table.  
5.1. And finally add ```redirect_uri``` to the ```oauth_client_endpoints``` table for ```client```.