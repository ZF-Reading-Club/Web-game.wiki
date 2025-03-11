* Authentication currently via the [JWT tokens](https://jwt.io/introduction) stored on client side via a HTTP only cookie.
### Authentication workflow:

1. [ Client ]  --->    [ POST /login (include credentials) ] --->    [ Server ]
                   
1. [ Server ]  --->    [Validate credentials (using database)]   --->  [ Set-Cookie: access_token_cookie=JWT (flask_jwt_extended module) ]  --->    [ Send response (attach Cookie)]   --->    [ Client ]                                                        
1. [ Client ]  --->    [Stores cookie in browser]  --->    [ Subsequent requests (include cookie with token in request)] --->    [ Server - protected API endpoint ]
                                                    
1. [ Server ]  --->    [Validate token (jwt_required)]  --->  [if valid, return protected data (optionally extract identity from token)]   --->    [ Client ]  

* Library used for jwt token handling: [flask_jwt_extended](https://flask-jwt-extended.readthedocs.io/en/stable)

### jwt features:
> Stateles (no login data stored on server)
> Handeled automatically on client side (built-in browser cookie handling)
                      
