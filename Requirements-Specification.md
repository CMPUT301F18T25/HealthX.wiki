USE CASES

Use Case 1 <br/>
Name: signUp <br/>
Participating actor: Patient or Care Provider <br/>
Goal: Create an account for the user <br/>
Trigger: User selects sign up button <br/>
PreCondition: User inputs valid user id, email, phone_number, and type of user (Patient or Care Provider) and clicks create account button <br/>
PostCondition: On success, account is created for user <br/>
Basic flow: <br/>
1. System displays text fields for user id, email, and phone number input from the user as well as a button to indicate the type of user account they are creating <br/>
2. User enters information and selects create account button <br/>
3. System creates user account and returns to login page <br/>
Exceptions: <br/>
3. If User enters an existing user id, email, and/or phone number or the information is in an invalid format such as no @ symbol in email, user id is less than 8 characters <br/>
3.1. System displays a specific error <br/>
3.2. System returns to step 1 <br/>


Use Case 2 <br/>
Name: login <br/>
Participating actor:  Patient or Care Provider <br/>
Goal: To log into the app with specified account <br/>
Trigger: User selects login button <br/>
PreCondition: User inputs account information associated with an existing account <br/>
PostCondition: On success, user is logged into the app with the account information they entered <br/>
Basic flow: <br/>
1. System displays login page with text fields for login information <br/>
2. User inputs login information into text fields and selects login <br/>
3. System validates information and displays the main page of the user account <br/>
Exceptions: <br/>
3. If system finds no existing account with inputted information <br/>
3.1. System displays an error <br/>
3.2. System returns to step 1 <br/>

Use Case 3 <br/>
Name: addProblem <br/>
Participating actor: Patient <br/>
Goal: Create a new problem entry <br/>
Trigger: User clicks add problem button <br/>
PreCondition: User enters title, date, and description of the problem and clicks create problem button <br/>
PostCondition: On success, go to problem page view with user’s added entry <br/>
Basic flow: <br/>
1. System displays text fields for problem title, date, and description <br/>
2. User inputs problem information into text fields and selects create problem <br/>
3. System returns user to problem page view and shows created problem in the list <br/>
Exceptions: <br/>
3. If User leaves title blank <br/>
3.1. System returns to step 1 <br/>

Use Case 4 <br/>
Name: addRecord <br/>
Participating Actor: Patient<br/>
Goal: Create a new record for an existing problem<br/>
Trigger: User clicks add record button <br/>
PreCondition: User enters selective information and clicks create record button <br/>
PostCondition: On success, go to record page view with user’s added entry <br/>
Basic flow: <br/>
1. System displays text fields for record title, comment as well as input fields for photos, geolocation, and body location <br/>
2. User inputs record information into text fields and adds photos, geolocation, and body location if wanted and selects create record <br/>
3. System returns user to record page view and shows created record in the list <br/>

Use Case 5<br/>
Name: AddPhotoForRecord <br/>
Participating Actor: patient <br/>
Goal: add a photo for a record<br/>
Trigger: click the addPhoto button <br/>
PreCondition: get the access for using camera and gallery <br/>
PostCondition: open the camera, allow user to take a photo, and save the photo <br/>
Basic Flow:<br/>
User press the button for taking photo<br/>
The application gets the permission of user’s camera and gallery<br/>
User open the camera and take a photo<br/>
System save the photo to the current record<br/>
Exceptions:<br/>
2. Permission denied <br/>
2.1 goes to 2<br/>
3. Photo size too large <br/>
3.1 goes to 3<br/>


Use Case 6<br/>
Name: DeleteRecordInProblemList <br />
Participating Actor: patient <br /> 
Goal: Deletes a new record in the existing problem <br /> 
Trigger: Swipe right on record (to delete) <br />
PreCondition: there exists a record such that it can be edited and the user swipes right <br />
PostCondition: the problem list is updated with <br />
Basic Flow:<br/>
User select the delete option for an existing record<br/>
The application prompts the user whether he really wants to delete it or not<br/>
User confirms to delete<br/>
The application updates the database<br/>
The application shows the updated list of records<br/>
Exceptions:<br/>
	???<br/>

Use Case 7<br/>
Name: EditRecordInProblemList <br />
Participating Actor:  patient <br />
Goal: edit an existing record to a existing problem <br />
Trigger: swipe left on record (to edit) <br />
PreCondition: there exists a record such that it can be edited and user swipes left<br />
PostCondition: edited record is in the problem list <br /> 
Basic Flow:<br/>
User select the edit option for an existing record<br/>
The application shows the user interface for EditRecord<br/>
User makes change to title/comment/date/geo-location/body location/photo<br/>
// if he wants to change the geo-location/photo, the application goes to the map/camera activity
User presses the save button<br/>
The application updates the database<br/>
The application shows the updated record<br/>
	Exceptions:<br/>
	3.1 TextTooLong<br/>
		3.1.1 the application shows the toast message indicating the new title or comment is too long<br/>
	3.2 PhotoSizeTooLarge<br/>
		3.2.1 the application shows the toast message indicating the new photo is invalid<br/>

Use Case 8<br/>
Name: EditUserProfile <br />
Participating Actor:  patient <br/>
Goal: update user contact information <br/>
Trigger: click edit profile button <br />
PreCondition: user is logged in <br />
PostCondition: user data updated and saved <br />
Basic Flow:
User clicks the edit button in his profile<br/>
The app goes to the sign up UI filled with current user info<br/>
// Do we allow changes on user id?<br/>
User makes changes to his profile<br/>
User clicks the save button<br/>
The app updates the database <br/>
The app shows the updated user profile<br/>
	Exceptions:<br/>
		3. TextInvalid<br/>
			3.1 user id exists, Name/Email/PhoneNumber contains inappropriate characters<br/>
			3.1.1 the app shows the toast message indicating which component is invalid<br/>



Use Case 9<br/>
Name: SlideShowRecordPhotos <br/>
Participating Actor: patient or care provider <br/>
Goal: open slideshow of photographs for the current record <br/>
Trigger: click view photos button <br/>
PreCondition: user is viewing a specific record <br/>
PostCondition: slideshow of old photos is opened <br/>
Basic Flow:<br/>
System shows all photos related to the medical problem <br/>
When user clicks on a “View Slideshow button” a slideshow of photos appears ordered by date when the photos were taken <br/>
Exceptions: <br/>
2. The photo library is empty <br/>
2.1. Slideshow button when clicked will produce an error message: <br/>
”There are no photos” <br/>



Use Case 10<br/>
Name: AddBodyLocationForRecord <br/>
Participating Actor: patient<br/>
Goal: Add a geo-location for a record<br/>
Trigger: After taking a photo, the cut-out-doll view shows up  <br/>
PreCondition: click on the cut-out-doll image  <br/>
PostCondition: pin the photo on the body location <br/>
Basic Flow: <br />
The system displays the cut out doll view of the body  <br />
The user selects the location where the record would be located <br />
The record is updated with the body location  <br />
The system returns back to the previous page <br />
Exceptions:<br/>
	2. The user wants to select a location that doesn’t exist in the cut out (such as toenail) <br/>
2.1. The user will need to select the closest location to where the issue is (nail -> foot) <br/>


Use Case 11 <br/>
Name: searchByKeyword <br/>
Participating Actor: Patient <br/>
Goal: User finds entries containing specified keywords <br/>
Trigger: User clicks the search bar <br/>
PreCondition: User knows what keywords they want to search for <br/>
PostCondition: On success, list of problems and records containing user’s inputted keywords are displayed as entries in a list <br/>
Basic Flow: <br/>
System displays a text field for user to input keywords <br/>
User enters keywords and clicks search icon or Enter <br/>
Systems displays the results of the keyword search as a list <br/>
Exceptions: <br/>
	3. No record matches the keyword <br/>
	3.1. User rerouted back to the search screen to search again <br/>

Use Case 12 <br/>
Name: searchByGeolocation <br/>
Participating Actor: Patient <br />
Goal: User finds entries containing specified keywords and near the specified geolocation <br/>
Trigger: User inputs geolocation and keywords into search bars <br/>
PreCondition: User knows what keywords they want to search for and search is specified to Geolocation <br/> 
PostCondition: On success, list of problems and records containing user’s inputted keywords and near the specified geolocation are displayed as entries in a list <br/>
Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User specifies type of search as geolocation, enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list with entries near the specified geolocation<br/>
Exceptions: <br/>
	3. No record matches the keyword and/or no entry near the geolocation with those keywords found <br/>
	3.1. User rerouted back to the search screen to search again <br/>



Use Case 13 <br/>
Name: searchByBodyLocation <br />
Participating Actor: Patient <br />
Goal: User finds entries containing specified keywords and near the specified body part location <br/>
Trigger: User inputs body part location and keywords into search bars <br />
PreCondition: User knows what keywords they want to search for and search is specified to Body Location <br /> 
PostCondition: On success, list of problems and records containing user’s inputted keywords and near the specified body part location are displayed as entries in a list <br />
Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User specifies type of search as body part location, enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list with entries near the specified body part location<br/>
Exceptions: <br/>
	3. No record matches the keyword and/or no entry near the body location with those keywords found <br/>
	3.1. User rerouted back to the search screen to search again <br/>



Use Case Name: ViewRecordPhotos <br/>
Participating Actor: patient or care provider <br/>
Goal: open gallery of photographs for the current record <br/>
Trigger: click view photos button <br/>
PreCondition: user is viewing a specific record <br/>
PostCondition: gallery of old photos is opened <br/>

Use Case Name: AddBodyLocationForRecord <br/>
Participating Actor: patient<br/>
Goal: add a photo for a record<br/>
Trigger: click the addPhoto button <br/>
PreCondition: get the access for using camera and gallery <br/>
PostCondition: open the camera, allow user to take a photo, and save the photo <br/>


Use Case Name: searchByKeyword <br/>
Participating Actor:  patient <br/>
Goal: Search through all problems and records containing the inputted keywords <br/>
Trigger: User enters Keywords into search <br/>
PreCondition:  search field is empty no either no search filter is specified or keyword search specified <br/>
PostCondition: List of problems and records containing user’s inputted keywords shown <br/>


Use Case Name: searchByGeolocation <br />
Participating Actor: Patient <br />
Goal: Search through all problems and records containing the inputted keywords and are near the specified geolocation<br />
Trigger: User inputs geolocation and keywords into search bars <br />
PreCondition: search field is empty and search is specified to Geolocation <br /> 
PostCondition: List of problems and records containing user’s inputted keywords and near specified geolocation shown <br />


Use Case Name: searchByBodyLocation <br />
Participating Actor: Patient <br />
Goal: Search through all problems and records containing the inputted keywords and are near the specified body part <br />
Trigger: User inputs body part and keywords into search bars <br />
PreCondition: search field is empty and search is specified to body part <br /> 
PostCondition: List of problems and records containing user’s inputted keywords and at the specified body part shown <br />


Use Case Name: AddGeoLocationForRecord <br />
Participating Actor:  Patient <br />
Goal: Add current location using google maps API for where you recorded that record <br />
Trigger: Toggle on “add location” when adding a new record <br />
PreCondition: Record is being created/edited <br />
PostCondition: Record has a location <br /> 


Use Case Name: careProviderNavigateAPatientProblem<br />
Participating Actor:  care provider <br /> 
Goal: see all the problems for a patient<br />
Trigger: care provider logged in, click on a specific patient<br />
PreCondition: care provider has a patient<br />
PostCondition: go to the problem history for a patient<br />


Use Case Name: careProviderAddPatients <br />
Participating Actor: care provider <br />
Goal: Add Patients to a care provider <br /> 
Trigger: care provider logged in, click on add patient button<br />
PreCondition: care provider viewing list of their patients <br />
PostCondition: patient added to care provider’s patients <br />


Use Case Name: careProviderAddComments <br/>
Participating Actor: care provider <br/>
Goal: Add comment to patients problems <br/>
Trigger: add comment button <br/>
PreCondition: Care provider selects patient problem <br/>
PostCondition: Care provider comments on the problem <br/>

Use Case Name: <br/>
Participating Actor:<br/>
Goal:<br/>
Trigger:<br/>
PreCondition:<br/>
PostCondition:<br/>

Use Case 15 <br/>
Name: careProviderNavigateAPatientProblem<br />
Participating Actor: Care Provider <br /> 
Goal: see all the problems for a patient<br />
Trigger: care provider logged in, click on a specific patient<br />
PreCondition: care provider has a patient<br />
PostCondition: go to the problem history for a patient<br />
Basic Flow: <br/>
The System displays a search field and a listview of all the patients that are registered  to the user.<br/>
The user either searches the patient by name  or selects from the list<br/>
The system displays all the problems history of the selected patient<br/>
Exceptions:<br/>
	2. The User searches a name that is not registered in the database. <br/>
	2.1. The System displays a “no results found” message. <br/>


Use Case 16 <br/>
Name: careProviderAddPatients <br />
Participating Actor: care provider <br />
Goal: Add Patients to a care provider <br /> 
Trigger: care provider logged in, click on add patient button<br />
PreCondition: care provider viewing list of their patients <br />
PostCondition: patient added to care provider’s patients <br />

Basic Flow: <br/>
The user clicks on the add button <br/>
The System opens new page and displays text fields for the user to fill <br/>
The User fill the mandatory text fields with patient information and clicks the save icon.<br />
The system registers the patient to the database and add the patient to the care provider's list of patients.<br />
The system returns back to the previous page <br />
Exceptions:<br/>
	3. The User doesn’t enter the mandatory information or the patient is already registered. <br/>
	3.1 The system displays a message to enter the information and highlights the text field. <br/>
	3.2 The system displays a message stating the patients is already registered. <br/>
	

Use Case 17
Name: careProviderAddComments <br/>
Participating Actor: care provider <br/>
Goal: Add comment to patients problems <br/>
Trigger: add comment button <br/>
PreCondition: Care provider selects patient problem <br/>
PostCondition: Care provider comments on the problem <br/>

Basic Flow: <br/>
1. The System displays a search field and a listview of all the patients that are registered  to the user.<br/>
2. The user either searches the patient by name  or selects from the list<br/>
3. The system displays all the problems history of the selected patient<br/>
4. The user selects the problem.<br/>
6. The user clicks the add record button to add a new record to the selected problem<br/>
7. The system displays a new page with text fields for the user to enter the comment.<br/>
8. The user enters a new comment and clicks the save icon. <br/>
9. The system updates the database with the new record and timestamp and returns to the previous page. <br/>
Exceptions:<br/>
	2. The User searches a name that is not registered in the database. <br/>
	2.1. The System displays a “no results found” message. <br/>
	7. The user submits an empty Title field.<br/>
	7.1 The system displays a message to enter the information and highlights the required text field.<br/>


Use Case 18 <br/>
Name: getContactInfoByUsername <br /> 
Participating Actor: Patient or Care Provider<br/>
Goal: Display contact information for a specific username<br/>
Trigger: User clicks a username <br/>
PreCondition: There’s a username to be clicked on <br/>
PostCondition: Contact information for that username is displayed <br/>
Basic Flow: <br/>
The user clicks on the info option from the main menu.<br/>
The system displays a new page with a search field <br/>
The user enters the user name. <br/>
The System displays the profile under the user name with the name of the user. <br/>
The user selects the profile. <br/>
The system retrieves the info from the database and  displays the contact info associated with the profile on a new page. <br/>
Exceptions:<br/>
	3. The user enters an invalid username <br/>
	3.1 The system displays a “no results found” message. <br/>
	4.  If the user is a patient, the user must have access to the contact info of only the care providers registered in the same clinic as the user. If the user is a care provider, the user must have access to the contact info of only the patients registered under the user. <br/>


Use Case 19 <br/>
Name: setNotificationFrequency <br/>
Participating Actor: patient <br/>
Goal: in case they forget about taking photo, set a reminder <br/>
Trigger: go to settings <br/>
PreCondition: get notification access <br/>
PostCondition: notification shows up every certain days <br/>
Basic Flow: <br/>
The patient starts at setting page <br/>
The patient click Reminder frequency setting <br/>
The patient chooses frequency of notifications. <br/>
The patient clicks on set frequency. <br/>

Use Case 20 <br/>
Name: deleteProblem <br/>
Participating Actor: patient <br/>
Goal: Remove a problem <br/>
Trigger: Viewing a problem’s record <br/>
PreCondition: Record exists and click the delete button <br/>
PostCondition: Problem and associated records get deleted <br/>
Basic Flow: <br/>
1. The patent clicks on a problem from the main menu.<br/>
2. The problem and its records show up. <br/>
3. The user clicks on delete problem at bottom of page. <br/>
4. The user is asked to confirm that they want to delete. <br/>
5. The problem is then deleted. <br/>
6. The patient is returned to the main menu displaying their other problems. <br/>

Use Case 21 <br/>
Name: editProblem <br/>
Participating Actor: patient <br/>
Goal: Edit a problem <br/>
Trigger: Viewing a problem’s record <br/>
PreCondition: Record exists and click the edit button <br/>
PostCondition: Problem gets edited <br/>
Basic Flow: <br/>
1. The user clicks on the Edit button from the swipe control on the record list<br/>
2. The system displays a the record page with editable fields<br/>
3. User edits the fields they want to update<br/>
4. User clicks save button<br/>
5. System updates the record and returns home<br/>

Exceptions<br/>
4.1 User clicks back button<br/>
4.1.1 System returns home<br/>



