**Swagger API Documentation:** 
1. Start SpringBoot Application
2. view in browser: http://localhost:8080/swagger-ui.html

### Environment Variables<br /><br />

The importance of securing the environmental variables is vital for the entire project. When in the production phase, the variables should not be completely exposed in the source code. The variables should be in the application.yml file but then injected from the EC2 instance for production. For example:


**application.yml**
```
JWT: Secret: ${env.secret}
```

Where env.secret is an environment variable in the production environment.

**LoginController**
```
@Value(“${JWT.Secret}”)
private String secret;
```
Currently, there are two environment variables in the application.yml file that need to be injected from the production environment.
### RSS interaction
```
Rss data response:
{
    "userId": 13,
    "email": "user@rss.com",
    "password": "*****",
    "profilePic": null,
    "firstName": "User",
    "lastName": "User",
    "admin": false
}
```
```
Account entity:
userId-int
RSSAccountId -int
points-int
admin-boolean
profile picture - (Stored as a blob, can be null)
email-string
firstName-string
lastName-string
```




Wireframes:
ERD:
