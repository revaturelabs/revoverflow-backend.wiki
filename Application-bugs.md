Application bug fixes with recommendations or improvements<br /><br />

**Endpoints:**<br /><br />

***UpdateQuestionAcceptedAnswerId:***<br />
Right now all this does is return the save method to do an update, as well as run a null check on the user id to make sure the question actually exists. You will need
to do the following to the code:

1. Get the question from the database
2. Ensure that only the accepted answer id is being updated
3. Check to make sure the accepted id matches with a corresponding id on the answer table
4. Set the accepted answer id.<br /><br />

endpoint here:<br />
Return timestamp with date.<br /><br />

endpoint here:<br />
description here<br /><br />

endpoint here:<br />
description here<br /><br />

**Security**:<br /><br />
**Spring Security / Swagger**:<br /><br />
In the WebSecurityConfig, the logic implementation has a known issue that deals with the Swagger and H2 URL/URI. When going into the Production and Deployment phase, the Swagger API and H2 console should be protected / blocked off to not allow accessibility. We have the Swagger UI and H2-console exposed for development purposes but this should be removed in production.


