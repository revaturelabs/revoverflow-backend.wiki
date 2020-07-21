# Spring Security using JWTs
"/login" endpoint is exposed for user login and authentication with RSS database. The login endpoint returns a user with a valid JWT token needed to access other endpoints on the api

## Using The JWT from the client/postman
JWT tokens must be provided in the request header in the format "Authorization" :"Bearer <token>" otherwise users will be denied access and a 403 error will be returned.
NOTE: The Authorization header follows the Bearer schema.
Upon accessing an endpoint using a JWT token the request is given an authority ("user","admin") as part of the Security Context. This will be needed for protecting admin endpoints on the server such as approving accepted answers by a user.

## Adding required authorities on protected server endpoints
Requiring endpoint authorities is accomplished using the @PreAuthorize("hasAuthority('user')") or @PreAuthorize("hasAuthority('admin')") annotations. Simply add this annotation above a method in the controller to require authorities before the method is reached. An example of a protected endpoint looks like this:
```java
@GetMapping("/{id}")
@PreAuthorize("hasAuthority('user')")
public User getUserById(@PathVariable int id) {
```


