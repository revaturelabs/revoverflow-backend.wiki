Refere to rss if doc exsits

Swagger API Documentation

http://localhost:8080/swagger-ui.html#/answer-controller/saveAnswerUsingPOST

## Steps for accessing H2 Console

### 1.
To access the H2 console on your web browser, start of by starting your Application file. Once the server is running, open up a browser window and type in the following URL: http://localhost:8080/h2-console/

### 2.
You should see the following window in your browswer:
![h2 console](https://i.imgur.com/4CvCJOW.png)

### 3.
Enter the following into the corresponding fields:

JDBC URL: jdbc:h2:file:C:/data/test

User Name: sa

Leave the other fields as is and click the 'Test Connection' button. If the test is successful, go ahead and click 'Connect'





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
