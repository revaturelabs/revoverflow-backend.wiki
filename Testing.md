Filler text here<br /><br />

-How to test with spring security<br />
-how to use test MVC<br />

Test Controllers:<br /><br />

**Question Controller Tests**<br />

***1. UpdateStatus***<br />
Tests the UpdateStatus method and asserts that if successful it should give a 200 HTTP response. Initially two instances of a question are created, 'questions' and 'testQuestions'. Both identical to each other except for the status. A stub is created which states that when the question service is called, it will always return 'testQuestions', which has a true value for its status. The value 'questions' is mapped to a JSON string, which is then sent to the request controller, which then updates the status to 'true'. Then, the tests asserts that the response was successful.

***2. UpdateQuestionAcceptedAnswer***<br />
Similar to the UpdateStatus test, except that it also tests to make sure that the status is set to true in the response.
