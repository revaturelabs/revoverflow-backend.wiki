## Future API implementations

### Better Testing<br /><br />

Testing EdgeCases would better improve the quality of the tests as an overall Testing purpose. It would not allow any discrepancies or flaws in the code that was written. Also doing more thorough testing would greatly improve the test, because adding more ‘assertion’ test statements assures the method is implemented correctly. 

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
### Error & Exception Handling<br /><br />

Improving testing Error and Exception Handling would produce better results for the application itself. Testing Errors and Exceptions would root out any issues that may or may not come up when the actual application is being used. Especially if the Exceptions are Unchecked that is able to be resolved with a try/catch block but not a Checked Exception which would not be able to be handled by Java.

### Swagger / API Endpoints<br /><br />

Before heading towards the Production Phase or Deployment Phase, the Swagger UI documentation should be removed from exposed API endpoints in the WebSecurityConfig file. Swagger API Documentation is mainly used for the Development Phase of the project for correctly implementing the methods when running the application. 

### EC2 and RDS Instance For Main Server:<br />
Plans to implement an RDS and EC2 instance for a fully functional database for deployment. Please refer to the project manager (probably Kenny) for further guidance.<br /><br />

### Up Votes:<br />
Apply an up vote system to answers, allowing associates to add their input on which answers they think best answers the question.<br /><br />

### Delete Post:<br />
As an Admin, you should be able to remove a question/response to a question to reduce the clutter of similar questions/responses.<br /><br />

### Notifications:<br />
As an Associate, you should be able to receive a notification when you log in if a question you have posted has answers. This way you can more easily check the status of your questions. You should also be able to see the notification in real time if already logged in.<br /><br />

Below are the wireframes, for any future implementation please refer to them if you need to:<br />
https://github.com/revaturelabs/revoverflow-frontend/wiki/Wireframes
