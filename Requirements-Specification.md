# USE CASES

### Use Case 1 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  |  US 03.01.01, US 03.01.02,03.01.03  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: signUp <br/>
User stories: US 03.01.01, US 03.01.02, 03.01.03<br/>
Participating actor: Patient or Care Provider <br/>
Goal: Create an account for the user <br/>
Trigger: User selects sign up on main page <br/>
PreCondition: User inputs valid user id, email, phone_number, and type of user (Patient or Care Provider) and clicks create account button <br/>
PostCondition: On success, account is created for user <br/>
##### Basic flow: <br/>
1. System displays text fields for user id, email, and phone number input from the user as well as a button to indicate the type of user account they are creating <br/>
2. User enters information and selects create account button <br/>
3. System creates user account and returns to login page <br/>
_Exceptions_: <br/>
3. If User enters an existing user id, email, and/or phone number or the information is in an invalid format such as no @ symbol in email, user id is less than 8 characters <br/>
3.1. System displays a specific error <br/>
3.2. System returns to step 1 <br/>

### Use Case 2 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

User stories: US 01.02.01<br/>
Name: login <br/>
Participating actor:  Patient or Care Provider <br/>
Goal: To log into the app with specified account <br/>
Trigger: User selects login on first page <br/>
PreCondition: User inputs account information associated with an existing account <br/>
PostCondition: On success, user is logged into the app with the account information they entered <br/>
##### Basic flow: <br/>
1. System displays login page with text fields for login information <br/>
2. User inputs login information into text fields and selects login <br/>
3. System validates information and displays the main page of the user account <br/>
_Exceptions_: <br/>
3. If system finds no existing account with inputted information <br/>
3.1. System displays an error <br/>
3.2. System returns to step 1 <br/>

### Use Case 3 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

User stories: 01.01.01, 01.01.02, 01.01.03, 08.01.01<br/>
Name: addProblem <br/>
Participating actor: Patient <br/>
Goal: Create a new problem entry <br/>
Trigger: User selects add icon after inputting problem information <br/>
PreCondition: User enters title, date, and description of the problem and clicks create problem button <br/>
PostCondition: On success, go to problem page view with user’s added entry <br/>
##### Basic flow: <br/>
1. System displays text fields for problem title, date, and description <br/>
2. User inputs problem information into text fields and selects create problem <br/>
3. System returns user to problem page view and shows created problem in the list <br/>
_Exceptions_: <br/>
2. If User inputs title over 30 characters or task description over 300 characters
2.1 System displays error and returns to step 1 <br/>
3. If User leaves title blank <br/>
3.1. System returns to step 1 <br/>
3. If User adds problem while offline</br>
3.2 System synchronizes the change when connectivity regained <br/>


### Use Case 4 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

User stories:US 01.05.01, 02.02.01, 02.03.01, 02.04.01, 02.05.01, 02.06.01, 02.08.01, 0.8.01.01<br/>
Name: addRecord <br/>
Participating Actor: Patient<br/>
Goal: Create a new record for an existing problem<br/>
Trigger: User selects add icon after inputting record information <br/>
PreCondition: User enters selective information and clicks create record button <br/>
PostCondition: On success, go to record page view with user’s added entry <br/>
##### Basic flow: <br/>
1. System displays text fields for record title, comment as well as input fields for photos, geolocation, and body location <br/>
2. User inputs record information into text fields and adds photos, geolocation, and body location if wanted and selects create record <br/>
3. System returns user to record page view and shows created record in the list with timestamp of when it was created <br/>
_Exceptions_: <br/>
3. If User adds record while offline <br/>
3.2 System synchronizes the change when connectivity regained <br/>

### Use Case 5 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: AddPhotoForRecord <br/>
User stories: 09.01.01, 09.01.02, 09.03.01<br/>
Participating Actor: patient <br/>
Goal: add a photo for a record<br/>
Trigger: user selects camera icon to access camera and takes a picture <br/>
PreCondition: get the access for using camera and gallery <br/>
PostCondition: open the camera, allow user to take a photo, and save the photo <br/>
##### Basic Flow:<br/>
1. User press the button for taking photo<br/>
2. The application gets the permission of user’s camera and gallery<br/>
3. User open the camera and take a photo<br/>
4. System save the photo to the current record<br/>
_Exceptions_:<br/>
2. Permission denied <br/>
2.1 goes to 2<br/>
3. Photo size too large <br/>
3.1 goes to 3<br/>
4. Over 10 photos limit saved <br/>
4.1 system displays error <br/>
4.2 system goes back to record page  <br /> 

### Use Case 6 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: deleteRecordFromProblemList <br />
Participating Actor: patient <br /> 
Goal: Deletes a new record in the existing problem <br /> 
Trigger: Swipe right on record (to delete) <br />
PreCondition: there exists a record such that it can be edited and the user swipes right <br />
PostCondition: the problem list is updated with selected problem deleted <br />
##### Basic Flow:<br/>
1. User select the delete option for an existing record<br/>
2. The application prompts the user whether he really wants to delete it or not<br/>
3. User confirms to delete<br/>
4. The application updates the database<br/>
5. The application shows the updated list of records<br/>
_Exceptions_: <br/>
4. If user deletes the record offline <br/>
4.1. The application synchronizes the change when connectivity regained


### Use Case 7

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: editRecordInProblemList <br />
Participating Actor:  patient <br />
Goal: edit an existing record to a existing problem <br />
Trigger: swipe left on record (to edit) <br />
PreCondition: there exists a record such that it can be edited and user swipes left<br />
PostCondition: edited record is in the problem list <br /> 
##### Basic Flow:<br/>
1. User select the edit option for an existing record<br/>
2. The application shows the user interface for EditRecord<br/>
3. User makes change to title/comment/date/geo-location/body location/photo<br/>
4. User presses the save button<br/>
5. The application updates the database<br/>
The application shows the updated record<br/>
	_Exceptions_:<br/>
	3.1 TextTooLong<br/>
		3.1.1 the application shows the toast message indicating the new title or comment is too long<br/>
	3.2 PhotoSizeTooLarge<br/>
		3.2.1 the application shows the toast message indicating the new photo is invalid<br/>
	5. If user edits the record offline
	5.1. The application synchronizes the change when connectivity regained

### Use Case 8

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: EditUserProfile <br />
User stories: 03.02.01<br/>
Participating Actor:  patient <br/>
Goal: update user contact information <br/>
Trigger: User selects person icon to edit their profile <br />
PreCondition: user is logged in <br />
PostCondition: user data updated and saved <br />
##### Basic Flow:
1. User clicks the edit button in his profile<br/>
2. The app goes to the sign up UI filled with current user info<br/>
3. User makes changes to his profile<br/>
4. User clicks the save button<br/>
5. The app updates the database <br/>
6. The app shows the updated user profile<br/>
	_Exceptions_:<br/>
		3. TextInvalid<br/>
			3.1 user id exists, Name/Email/PhoneNumber contains inappropriate characters<br/>
			3.1.1 the app shows the toast message indicating which component is invalid<br/>

### Use Case 9

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: SlideShowRecordPhotos <br/>
User stories: 02.10.01, 09.02.01<br/>
Participating Actor: patient or care provider <br/>
Goal: open slideshow of photographs for the current record <br/>
Trigger: User selects photo library to view slideshow <br/>
PreCondition: user is viewing a specific record <br/>
PostCondition: slideshow of old photos is opened <br/>
##### Basic Flow:<br/>
1. System shows all photos related to the medical problem <br/>
2. When user clicks on a “View Slideshow button” a slideshow of photos appears ordered by date when the photos were taken <br/>
_Exceptions_: <br/>
2. The photo library is empty <br/>
2.1. Slideshow button when clicked will produce an error message: <br/>
”There are no photos” <br/>

### Use Case 10

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: AddBodyLocationForRecord <br/>
User stories: 11.01.01, 11.02.01, 11.03.01, 11.04.01 <br/>
Participating Actor: patient<br/>
Goal: Add a body location for a record<br/>
Trigger: After taking a photo, the cut-out-doll view shows up  <br/>
PreCondition: click on the cut-out-doll image  <br/>
PostCondition: pin the photo on the body location <br/>
##### Basic Flow: <br />
1. The system displays the cut out doll view of the body  <br />
2. The user selects the location where the record would be located <br />
3. The record is updated with the body location  <br />
4. The system returns back to the previous page <br />
_Exceptions_:<br/>
	2. User wants to select either front or back <br/>



### Use Case 11 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: searchByKeyword <br/>
User stories: 04.01.01<br/>
Participating Actor: Patient <br/>
Goal: User finds entries containing specified keywords <br/>
Trigger: User enters keywords into the search bar and selects search button or enter <br/>
PreCondition: User knows what keywords they want to search for <br/>
PostCondition: On success, list of problems and records containing user’s inputted keywords are displayed as entries in a list <br/>
##### Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list <br/>
_Exceptions_: <br/>
	3. No record matches the keyword <br/>
	3.1. User rerouted back to the search screen to search again <br/>

### Use Case 12 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: searchByGeolocation <br/>
User stories: 04.02.01<br/>
Participating Actor: Patient <br />
Goal: User finds entries containing specified keywords and near the specified geolocation <br/>
Trigger: User inputs geolocation and keywords into search bars and selects search <br/>
PreCondition: User knows what keywords they want to search for and search is specified to Geolocation <br/> 
PostCondition: On success, list of problems and records containing user’s inputted keywords and near the specified geolocation are displayed as entries in a list <br/>
##### Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User specifies type of search as geolocation, enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list with entries near the specified geolocation<br/>
_Exceptions_: <br/>
	3. No record matches the keyword and/or no entry near the geolocation with those keywords found <br/>
	3.1. User rerouted back to the search screen to search again <br/>

### Use Case 13 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: searchByBodyLocation <br />
User stories: 04.03.01<br/>
Participating Actor: Patient <br />
Goal: User finds entries containing specified keywords and near the specified body part location <br/>
Trigger: User inputs body part location and keywords into search bars and selects search <br />
PreCondition: User knows what keywords they want to search for and search is specified to Body Location <br /> 
PostCondition: On success, list of problems and records containing user’s inputted keywords and near the specified body part location are displayed as entries in a list <br />
##### Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User specifies type of search as body part location, enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list with entries near the specified body part location<br/>
_Exceptions_: <br/>
	3. No record matches the keyword and/or no entry near the body location with those keywords found <br/>
	3.1. User rerouted back to the search screen to search again <br/>

### Use Case 14

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: AddGeoLocationForRecord <br />
User stories: 10.01.01<br/>
Participating Actor:  Patient <br />
Goal: Add current location using google maps API for where you recorded that record <br />
Trigger: Toggle on “add location” when adding a new record <br />
PreCondition: Record is being created/edited <br />
PostCondition: Record has a location <br /> 

##### Basic Flow: <br />
1.The system displays a Textfield as well as a map view  <br />
2.The user selects the location on the map or enters coordinates <br />
3.The record is updated with the location  <br/>
4. The system returns back to the previous page <br />
_Exceptions_: <br/>
	2. The user wants to select a location that doesn’t exist<br/>
2.1. The system responds with an error message and prompting the user to find another location for the record  <br/>

### Use Case 15 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: careProviderNavigateAPatientProblemOrRecord<br />
User stories: 07.01.02<br/>
Participating Actor: Care Provider <br /> 
Goal: see all the problems for a patient<br />
Trigger: care provider logged in and selects a specific patient (and problem)<br />
PreCondition: care provider has a patient<br />
PostCondition: go to the related info for a patient<br />
##### Basic Flow: <br/>
1. The System displays a search field and a listview of all the patients that are registered to the user.<br/>
2. The user either searches the patient by name  or selects from the list<br/>
3. The system displays all the problems history of the selected patient<br/>
4. Care provider selects a problem <br/>
5. System displays the details of the patient’s problem <br/>
_Exceptions_:<br/>
	2. The User searches a name that is not registered in the database. <br/>
	2.1. The System displays a “no results found” message. <br/>

### Use Case 16 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: careProviderAddPatients <br />
User stories: 07.01.01<br/>
Participating Actor: care provider <br />
Goal: Add Patients to a care provider <br /> 
Trigger: care provider logged in and selects plus icon to add patient<br />
PreCondition: care provider viewing list of their patients <br />
PostCondition: patient added to care provider’s patients <br />

##### Basic Flow: <br/>
1. The user clicks on the add button <br/>
2. The System opens new page and displays text fields for the user to fill <br/>
3. The User fill the mandatory text fields with patient information and clicks the save icon.<br />
4. The system registers the patient to the database and add the patient to the care provider's list of patients.<br />
5. The system returns back to the previous page <br />
_Exceptions_:<br/>
	3. The User doesn’t enter the mandatory information or the patient is already registered. <br/>
	3.1 The system displays a message to enter the information and highlights the text field. <br/>
	3.2 The system displays a message stating the patients is already registered. <br/>
	

### Use Case 17

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: careProviderAddComments <br/>
User stories: 07.01.03<br/>
Participating Actor: care provider <br/>
Goal: Add comment to patients problems <br/>
Trigger: User selects plus icon on patient problem to add a comment <br/>
PreCondition: Care provider selects patient problem <br/>
PostCondition: Care provider comments on the problem <br/>

##### Basic Flow: <br/>
1. The System displays a search field and a listview of all the patients that are registered  to the user.<br/>
2. The user either searches the patient by name  or selects from the list<br/>
3. The system displays all the problems history of the selected patient<br/>
4. The user selects the problem.<br/>
6. The user clicks the add record button to add a new record to the selected problem<br/>
7. The system displays a new page with text fields for the user to enter the comment.<br/>
8. The user enters a new comment and clicks the save icon. <br/>
9. The system updates the database with the new record and timestamp and returns to the previous page. <br/>
_Exceptions_:<br/>
	2. The User searches a name that is not registered in the database. <br/>
	2.1. The System displays a “no results found” message. <br/>
	7. The user submits an empty Title field.<br/>
	7.1 The system displays a message to enter the information and highlights the required text field.<br/>


### Use Case 18 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: getContactInfoByUsername <br /> 
User stories: 03.03.01<br/>
Participating Actor: Patient or Care Provider<br/>
Goal: Display contact information for a specific username<br/>
Trigger: User selects a username <br/>
PreCondition: There’s a username to be clicked on <br/>
PostCondition: Contact information for that username is displayed <br/>
#### Basic Flow: <br/>
1. When the app starts, the system displays all the problems or patients listed. <br/>
2. The user click on the problem or the patients from the list.  <br/>
3. The associated contact info of the care provider or the user is shown.  <br/>

### Use Case 19 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: setNotificationFrequency <br/>
User stories: 02.09.01<br/>
Participating Actor: Patient<br/>
Goal: in case they forget about taking photo, set a reminder <br/>
Trigger: Notification toggled in add comment or edit o <br/>
PreCondition: get notification access <br/>
PostCondition: notification shows up every certain days <br/>
##### Basic Flow: <br/>
1. The patient starts at setting page <br/>
2. The patient click Reminder frequency setting <br/>
3. The patient chooses frequency of notifications. <br/>
4. The patient clicks on set frequency. <br/>

### Use Case 20 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: deleteProblem <br/>
User stories: 01.04.01, 08.01.01 <br/>
Participating Actor: patient <br/>
Goal: Remove a problem <br/>
Trigger: User swipes right to delete or selects delete option in edit problem <br/>
PreCondition: Record exists and click the delete button <br/>
PostCondition: Problem and associated records get deleted <br/>
##### Basic Flow: <br/>
1. The patent clicks on a problem from the main menu.<br/>
2. The problem and its records show up. <br/>
3. The user clicks on delete problem at bottom of page. <br/>
4. The user is asked to confirm that they want to delete. <br/>
5. The problem is then deleted. <br/>
6. The patient is returned to the main menu displaying their other problems. <br/>
_Exceptions_: <br/>
3. If User deletes problem while offline <br/>
3.2. System synchronizes the change when connectivity regained </br>

### Use Case 21 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: editProblem <br/>
User stories: 01.03.01, 08.01.01<br/>
Participating Actor: patient <br/>
Goal: Edit a problem <br/>
Trigger: User swipes left or selects edit problem icon <br/>
PreCondition: Record exists and click the edit button <br/>
PostCondition: Problem gets edited <br/>
##### Basic Flow: <br/>
1. The user clicks on the Edit button from the swipe control on the record list <br/>
2. The system displays a the record page with editable fields<br/>
3. User edits the fields they want to update<br/>
4. 
User clicks save button<br/>
System updates the record and returns home<br/>
5.
User clicks back button<br/>
System returns home<br/>
_Exceptions_: <br/>
4. If User edits a problem while offline <br/>
4.1 System synchronizes the change when connectivity regained <br/>

### Use Case 22<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: ViewPatientMap<br/>
User stories: 10.02.01, 10.03.01<br/>
Participating Actor: care provider<br/>
Goal: view a map with marked locations of all records for a patient<br/>
Trigger: User selects map icon option in the sidebar<br/>
PreCondition: select specific patient,  open sidebar<br/>
PostCondition: display a map with all the patient’s record’s locations<br/>
##### Basic Flow: <br/>
1. User opens sidebar with a patient selected, and clicks view map button<br/>
2. System displays a map page with icons indicating the patient's record locations<br/>
3. User clicks back button<br/>
4. System returns home with that patient selected<br/>

### Use Case 23<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

User story: 02.01.01 <br/>
Name: ViewRecord <br/>
Participating Actor: patient and care provider <br/>
Goal: View records for a given problem <br/>
Trigger: The user selects a problem from the list <br/>
PreCondition : There are problems with records for the user to select <br/>
PostCondition : The user is able to successfully view the records <br/>

### Use Case  <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: View Patient <br/>
User stories: 06.01.01<br/>
Participating Actor: Care Provider<br/>
Goal: The care provider should be able to view the list of patients <br/>
Trigger: The care provider wants to view patients<br/>
PreCondition: The app opens up displaying the patient list <br/>
PostCondition:The care provider successfully views the patient <br/>
#### Basic Flow: <br/>
1. The care provider logs in <br/>
2. The system displays a list of patient assigned to the care provider <br/>
3. The care provides views the patients <br/>

### Exception : <br/>
2. The care provider has no patients assigned <br/> 
2.1 They system displays an empty list <br/>

### Use Case  <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: View Photograph <br/>
User stories: US 09.02.01 <br/>
Participating Actor: Care Provider or Patient<br/>
Goal:To view any attached photographs for a record <br/>
Trigger:The care provider selects the record of the patient <br/>
PreCondition:There should be a record associated with the patient problem <br/>
PostCondition: The care provider successfully views the photograph <br/>
#### Basic Flow: <br/>
1. The care provider selects the record of the patient <br/>
2. The system displays record info <br/>
3. Care provider navigates to the location of the photograph and views the photograph <br/>

### Exception : <br/>
1. There is no record assigned <br/> 
1.1. The system displays a message that states there are no records <br/>
2. The record info has no photo attached to it <br/>
2.1 The system just displays the record info without a photo <br/>




### Use Case  <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: Upload Photo<br/>
User stories: US 11.01.01 <br/>
Participating Actor: Patient <br/>
Goal:To be able to upload front and back body-location photos to indicate location <br/>
Trigger:The user creates or selects the record to which the photos should be added to <br/>
PreCondition:There should be a record or the user should create a new record<br/>
PostCondition: The user has been able to upload front and back body-location photos. <br/>
#### Basic Flow: <br/>
1. The user chooses a record. <br/>
2. The system displays record info <br/>
3. The user uploads front and back body-location <br/>
4. The system successfully update it. <br/>

### Exception : <br/>
1.There is no record <br/> 
1.1. The user selects or creates a record<br/>
3.Unable to upload a photo because of size <br/>
3.1 User chooses another photo to upload again <br/>




### Use Case  <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Content Cell  |
| User Stories  | Content Cell  |
| Participating Actor(s)  | Content Cell  |
| Goal  | Content Cell  |
| Trigger  | Content Cell  |
| PreCondition  | Content Cell  |
| PostCondition  | Content Cell  |

Name: ViewBodyLocationPoint<br/>
User stories: US 11.04.01 <br/>
Participating Actor: Patient <br/>
Goal:To show the patient the part of the body they want <br/>
Trigger:The patient wants to view a specific location on their body <br/>
PreCondition: There should be a clear indicator of a point <br/>
PostCondition: The user successfully views the part of the body location <br/>
#### Basic Flow: <br/>
1. The users selects the record <br/>
2. The system displays the body location with a point on the body<br/>


### Exception : <br/>
1. There is no record <br/> 
 1.1) The system displays a message that states "there is no record"<br/>









