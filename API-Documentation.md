### Swagger API Documentation:
1. Start SpringBoot Application
2. view in browser: http://localhost:8080/swagger-ui.html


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
&nbsp;userId-int
&nbsp;RSSAccountId -int
&nbsp;points-int
&nbsp;admin-boolean
&nbsp;profile picture - (Stored as a blob, can be null)
&nbsp;email-string
&nbsp;firstName-string
&nbsp;lastName-string
```

**ERD:** <br />
<img src="https://github.com/revaturelabs/revoverflow-frontend/blob/master/src/logo/rev-overflow-ERD.PNG">
</p>