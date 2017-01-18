The page documents the REST API calls for the user service layer.

## Supported authentication methods 
### GET /api/protected/authenticationmethods
Returns a list of authentication methods.
#### Example:
#### URL:    
https://localhost:8443/eurekaclinical-user-service/api/protected/authenticationmethods
#### Return: 
[{"id":1,"name":"LOCAL","description":"Stored within Eureka!"},{"id":2,"name":"LDAP","description":"Managed by an LDAP server"},{"id":3,"name":"OAUTH","description":"Managed by an OAuth provider"}]

### GET /api/protected/authenticationmethods/{id}
Returns authentication method with the specified numerical id, or a 404 (NOT FOUND) status code if no authentication method exists with the specified id.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/authenticationmethods/1
#### Return: 
{"id":1,"name":"LOCAL","description":"Stored within Eureka!"}

### GET /api/protected/authenticationmethods/byname/{name}
Returns authentication method with the specified unique name, or a 404 (NOT FOUND) status code if no authentication method exists with the specified name.

## Users
### GET /api/protected/users
Returns list of all users.
Must be an admin user.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/users
#### Return: 
[{"type":"LOCAL","id":1,"username":"superuser","roles":[1,2],"created":null,"active":true,"firstName":"super","lastName":"user","fullName":"Superuser","email":"no-reply@localhost","organization":"N/A","lastLogin":1483982872983,"title":null,"department":null,"loginType":"INTERNAL","verified":true,"verificationCode":null,"password":"","passwordExpiration":}]

### GET /api/protected/users/{id}
Returns user with the specified numerical id, or a 404 (NOT FOUND) status code if no user exists with the specified id.
If an admin user, can call with any valid user id.
If a regular user, can only call with the current user's id, or returns the 403 (FORBIDDEN) status code.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/users/1
#### Return: 
[{"type":"LOCAL","id":1,"username":"superuser","roles":[1,2],"created":null,"active":true,"firstName":"super","lastName":"user","fullName":"Superuser","email":"no-reply@localhost","organization":"N/A","lastLogin":1483982872983,"title":null,"department":null,"loginType":"INTERNAL","verified":true,"verificationCode":null,"password":"","passwordExpiration":}]

### GET /api/protected/users/me
Returns the currently logged in user.
#### Example:
#### URL: 
https://localhost:8443/eurekaclinical-user-service/api/protected/users/me
#### Return: 
[{"type":"LOCAL","id":1,"username":"superuser","roles":[1,2],"created":null,"active":true,"firstName":"super","lastName":"user","fullName":"Superuser","email":"no-reply@localhost","organization":"N/A","lastLogin":1483982872983,"title":null,"department":null,"loginType":"INTERNAL","verified":true,"verificationCode":null,"password":"","passwordExpiration":}]

### POST /api/protected/users
Creates a new user.
If successful, returns the created user's URI and a 302 (CREATED) status code.
Must be an admin user.

### POST /api/protected/users/passwordchangerequest
Submits a password change request for the current user.
Returns nothing.

### PUT /api/protected/users/{id}
Submits an updated user with the specified unique numerical id.
If an admin user, can call with any valid user id.
If a regular user, can only call with the current user's id.
Returns nothing.

## User account requests

### POST /api/userrequest
Submits a new user request.
If successful, returns the user request's URI and a 302 (CREATED) status code.

### PUT /api/userrequest/verify/{code}
Verifies a previously submitted user account request.
Returns nothing.

## OAuth providers

### GET /api/protected/oauthproviders
Returns a list of the possible OAuth providers.
#### Example:
#### URL:    
https://localhost:8443/eurekaclinical-user-service/api/protected/oauthproviders
#### Return: 
[{"id":1,"name":"SSLTwitterProvider","description":"Twitter"},{"id":2,"name":"Google2Provider","description":"Google"},{"id":3,"name":"GitHubProvider","description":"GitHub"}]

### GET /api/protected/oauthproviders/{id}
Returns the OAuth provider with the specified numerical unique id, or a 404 (NOT FOUND) status code if no OAuth provider with the specified id is supported.
#### Example:
#### URL:    
https://localhost:8443/eurekaclinical-user-service/api/protected/oauthproviders/1
#### Return: 
{"id":1,"name":"SSLTwitterProvider","description":"Twitter"}

### GET /api/protected/oauthproviders/byname/{name}
Returns the OAuth provider with the specified unique name, or a 404 (NOT FOUND) status code if no OAuth provider exists with the specified name.
#### Example:
#### URL:    
https://localhost:8443/eurekaclinical-user-service/api/protected/oauthproviders/byname/SSLTwitterProvider
#### Return: 
{"id":1,"name":"SSLTwitterProvider","description":"Twitter"}

## Password reset

###POST /api/passwordresetrequest/{username}
Resets the password for the user with the specified unique username.