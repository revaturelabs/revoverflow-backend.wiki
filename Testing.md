Filler text here<br /><br />

**How to test with spring security**<br />
Since implementing Spring Security, testing was a challenge on its own. While applying the @PreAuthorize annotations to each API Endpoints, and also encoding ```hasAuthority```, the Testing stage must also implement the credentials in as a mock version. 

-how to use test MVC<br />

Test Controllers:<br /><br />

**Question Controller Tests**<br />

***1. UpdateStatus***<br />
Tests the UpdateStatus method and asserts that if successful it should give a 200 HTTP response. Initially two instances of a question are created, 'questions' and 'testQuestions'. Both identical to each other except for the status. A stub is created which states that when the question service is called, it will always return 'testQuestions', which has a true value for its status. The value 'questions' is mapped to a JSON string, which is then sent to the request controller, which then updates the status to 'true'. Then, the tests asserts that the response was successful.

***2. UpdateQuestionAcceptedAnswer***<br />
Similar to the UpdateStatus test, except that it also tests to make sure that the status is set to true in the response.

**Login Controller Tests**<br />
The LoginControllerTests file would not need the @WithMockUser annotation, because there are no API Endpoints that are being tested. But what does need to be tested is the log in implementation itself. This portion of the Spring Security Test is to verify if a User would be returned with their data AFTER logging in with correct credentials and JWT token is verified as well. But if there is no token and no User with incorrect credentials would not be able to log in. 

**User Controller Tests**<br />
In order to test the routes / HTTP Protocol, Mock credentials must be used to have access to the API Endpoints. In order to test the Endpoints in the Controller package, @WithMockUser annotation must be used. Without the Mock credentials, the test would fail. Because @PreAuthorized is used at each API Endpoint, so does each Mock test must have Mock credentials. 

Example of @WithMockUser:

```
@Test
@WithMockUser(username = "example@example.com", password = "1234ABCD", authorities = "user")
public void will_return_user_with_a_status_of_200() throws Exception

```

Test Services / Config:<br /><br />

**JWTUtil Tests**<br />
For the testing purpose of the JwtUtilTest, this Test file would run tests that would Mock the method of generating a JWT Token. What should be tested are:
* If the JWT Token is actually generated
* If the Token would be able to generate a token and also be able to retrieve the correct data of the User who is logging in
* If the Token is generated, but the User has not been granted authority and would not be allowed access. A status code of 403 should be returned.

**User Service Tests**<br />
Within the UserServiceTest, the testing portion is to test whether a User who is logging in has the Role of “Admin” or “User”. This will either grant their request to be allowed access or be denied to said Role. An “Admin” would be logged in as a “User” but has the authority to play both roles. A “User” is only granted one role if logged in.
