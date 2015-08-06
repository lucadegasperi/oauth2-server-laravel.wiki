1. To enable this grant add the following to the ```app/config/lucadegasperi/oauth2-server-laravel/oauth2.php``` configuration file.
    ```php
    'grant_types' => [
        'password' => [
            'class' => '\League\OAuth2\Server\Grant\PasswordGrant',
            'callback' => '\YourAppNamespace\Verifier@verify',
            'access_token_ttl' => 3600
        ]
    ]
    ```

2. Create a class with a ```verify``` method where you check if the provided user is a valid one.

    ```php
    <?php namespace App;
    
    use Illuminate\Support\Facades\Auth;
    
    class Verifier
    {
      public function verify($username, $password)
      {
          $credentials = [
            'email'    => $username,
            'password' => $password,
          ];
    
          if (Auth::once($credentials)) {
              return Auth::user()->id;
          }
    
          return false;
      }
    }
    ``` 


3. Next add a sample `client` to the `oauth_clients` table.  


4. Finally set up a route to respond to the incoming access token requests.

    ```php
    Route::post('oauth/access_token', function() {
        return Response::json(Authorizer::issueAccessToken());
    });
    ```