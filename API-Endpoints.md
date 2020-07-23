List of current application endpoints:<br /><br />

GetQuestionsByUserId   
```
Full description here
```

GetRecentQuestions  
```
Full description here
```

GetAnswersByUserId   
```
Full description here
```

GetUnconfirmedQuestions 
```
Full description here
```

GetUserInformationByUserId 
```
Full description here
```

GetQuestionByQuestionId 
```
Full description here
```

GetAnswersByQuestionId 
```
Full description here
```

GetAnswerByAnswerId 
```
Full description here
```

PostQuestion
```
This method is able to create new question posts.
It can also update an existing question post when a user is attempting to update it.
Spring automatically searches for a matching existing ID first to determine which method to use.
The ID does not need to be explicitly provided.
```

PostAnswer 
```
This method is able to create new answer posts.
It can also update an existing answer post when a user is attempting to update it.
Spring automatically searches for a matching existing ID first to determine which method to use.
The ID does not need to be explicitly provided.
```

Login
```
Full description here
```

UpdateQuestionAcceptedAnswerId 
```
This endpoint updates the AcceptedId on the Questions table. 
This indicates that the user who posted the question has accepted 
an answer as the best one.
```

UpdateQuestionStatus
```
This endpoint updates the Status on the question from 'false' to 'true'. 
Indicating an admin finds the answer chosen for the question acceptable. 
After doing a null check on the acceptedId, there is a check to make sure 
that a user is not updating the question maliciously, (ie, updating other 
parts of the question such as the acceptedId). Then there is a check to 
see if the status isn't already true, and if not, the method sets the status 
to true. Then the method grabs the answer id on the Answer table associated 
with the acceptedId, and adds the points to the user who posted that answer.
```