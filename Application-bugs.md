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
In the WebSecurityConfig, the logic implementation has a known issue that deals with the Swagger URL/URI. The known issue that is found and can be a bug in the application is that the Spring Security does not allow Swagger to pass through without Token. When going into the Production and Deployment phase, the Swagger API should be protected / blocked off to not allow accessibility. 

**RSS:**<br /><br />
endpoint here:<br />
description here<br /><br />

