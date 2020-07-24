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

Asana Board:
https://app.asana.com/0/home/1184073714371731
Asana Board:
https://app.asana.com/0/home/1184073714371731

Revature Swag Shop is HOSTED, please leverage the following URL's to interact with it
- Jenkins:  http://ec2-34-203-75-254.compute-1.amazonaws.com:8080/jenkins
- Angular Application:  http://ec2-34-203-75-254.compute-1.amazonaws.com:9000
- Account Service:  http://ec2-34-203-75-254.compute-1.amazonaws.com:10001
- Cart Service:  http://ec2-34-203-75-254.compute-1.amazonaws.com:10002
- Evaluation Service:  http://ec2-34-203-75-254.compute-1.amazonaws.com:10000
- Inventory Service:  http://ec2-34-203-75-254.compute-1.amazonaws.com:10003
WG
Willliam GentryYesterday at 9:21am
Credentials to log into the Angular Application:
- admin@rss.com / Password123!
- user@rss.com / Password123!
WG
Willliam GentryYesterday at 9:22am
Github Repositories:
- Frontend: https://github.com/revaturelabs/rss-frontend
- Account Service: https://github.com/revaturelabs/rss-account-service
- Evaluation Service: https://github.com/revaturelabs/rss-evaluation-service
- Inventory Service: https://github.com/revaturelabs/rss-inventory-service
- Cart Service: https://github.com/revaturelabs/rss-cart-service
