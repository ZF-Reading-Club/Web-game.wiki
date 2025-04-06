* Authentication currently via the [JWT tokens](https://jwt.io/introduction) stored on client side via a HTTP only cookie.
### Authentication workflow

1. [ Client ]  --->    [ POST /login (include credentials) ] --->    [ Server ]
                   
1. [ Server ]  --->    [Validate credentials (using database)]   --->  [ Set-Cookie: access_token_cookie=JWT (flask_jwt_extended module) ]  --->    [ Send response (attach Cookie)]   --->    [ Client ]                                                        
1. [ Client ]  --->    [Stores cookie in browser]  --->    [ Subsequent requests (include cookie with token in request)] --->    [ Server - protected API endpoint ]
                                                    
1. [ Server ]  --->    [Validate token (jwt_required)]  --->  [if valid, return protected data (optionally extract identity from token)]   --->    [ Client ]  

* Library used for jwt token handling: [flask_jwt_extended](https://flask-jwt-extended.readthedocs.io/en/stable)

![Player login workflow](https://github.com/user-attachments/assets/ef95610d-2907-4f45-87e0-ae5d3bee47cf)

### jwt features
> Stateles (no login data stored on server)
> Handeled automatically on client side (built-in browser cookie handling)

# 

### jwt TLDR
* When client sends valid username and password, a jwt token is issued on server side containing the user identity. This token is returned to client in a  response. This response tells the user browser to store the jwt token in a HTTP cookie. On each subsequent request from the cliet to the server, the cookie with jwt token is included in the request header automatically by browser. On server side, the jwt token is validated and if valid, access is granted to requested protected server resource.
* On server side, the API endpoints to protect needs to be wrapped with the "@jwt_required" decorator. For such endpoints, valid jwt token present in the request is required. 
                   

   
