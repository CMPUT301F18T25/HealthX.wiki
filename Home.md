Welcome to the HealthX wiki!
Use Case 3
Name: AddProblem <br/>
Participating actor: Patient <br/>
Goal: Create a new problem entry <br/>
Trigger: User clicks add problem button <br/>
PreCondition: User enters title, date, and description of the problem and clicks create problem button <br/>
PostCondition: On success, go to problem page view with user’s added entry <br/>
Basic flow: 
1. System displays text fields for problem title, date, and description
2. User inputs problem information into text fields and selects create problem
3. System returns user to problem page view and shows created problem in the list
Exceptions: 
3. If User leaves title blank
3.1. System returns to step 1
