##Setup
> To enable this grant add the following to the ```app/config/oauth2.php``` configuration file
> ```php
> 'grant_types' => [
>     'client_credentials' => [
>         'class' => '\League\OAuth2\Server\Grant\ClientCredentialsGrant',
>         'access_token_ttl' => 3600
>     ]
> ]
> ```

##Implementation