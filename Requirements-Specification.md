# USE CASES

### Use Case 1 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | signUp  |
| User Stories  | 03.01.01, 03.01.02, 03.01.03  |
| Participating Actor(s)  | Patient or Care Provider  |
| Goal  | Create an account for the user   |
| Trigger  | User selects sign up on main page  |
| PreCondition  | User inputs valid user id, email, phone_number, and type of user (Patient or Care Provider) and clicks create account button |
| PostCondition  | On success, an account is created for user  |

#### Basic flow: <br/>
1. System displays text fields for user id, email, and phone number input from the user as well as a button to indicate the type of user account they are creating <br/>
2. User enters information and selects create account button <br/>
3. System creates user account and returns to login page <br/>

#### Exceptions: <br/>
3. If User enters an existing user id, email, and/or phone number or the information is in an invalid format such as no @ symbol in email, user id is less than 8 characters <br/>
 3.1. System displays a specific error <br/>
 3.2. System returns to step 1 <br/>

### Use Case 2 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | login   |
| User Stories  | 01.02.01, 03.04.01, 03.05.01  |
| Participating Actor(s)  | Patient or Care Provider  |
| Goal  | To log into the app with specified account  |
| Trigger  | User selects login on the first page  |
| PreCondition  | User inputs account information associated with an existing account |
| PostCondition  | On success, the user is logged into the app with the account information they entered   |

#### Basic flow: <br/>
1. System displays login page with text fields for login information <br/>
 1.1 User may choose to login with either code or credentials
2. User inputs login information into text fields and selects login <br/>
3. System validates information and displays the main page of the user account <br/>

#### Exceptions : <br/>

3. If system finds no existing account with inputted information <br/>
 3.1. System displays an error <br/>
 3.2. System returns to step 1 <br/>

### Use Case 3

| Category  | Details |
| ------------- | ------------- |
| Name  | GenerateShortCode |
| User Stories  | 03.07.01, 03.04.01, 03.06.01  |
| Participating Actor(s)  | Patient |
| Goal  | get a short code to use for login or share  |
| Trigger  | User selects option to generate code in their profile  |
| PreCondition  | user is already signed up and logged in  |
| PostCondition  | user receives a short login code |

#### Basic Flow:
1. User selects generate code option their profile sidebar<br/>
2. The system generates a new unique code and associates it with the user account<br/>
3. User receives their new code<br/>
 3.1 User may choose to share their code with a care provider

### Use Case 4 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | addProblem |
| User Stories  | 01.01.01, 01.01.02, 01.01.03, 08.01.01  |
| Participating Actor(s)  | Patient |
| Goal  | Create a new problem entry |
| Trigger  | User selects add icon after inputting problem information  |
| PreCondition  | User enters the title, date, and description of the problem and clicks create problem button |
| PostCondition  | On success, go to problem page view with user’s added entry  |

#### Basic flow: <br/>
1. System displays text fields for problem title, date, and description <br/>
2. User inputs problem information into text fields and selects create problem <br/>
3. System returns user to problem page view and shows created problem in the list <br/>

#### Exceptions : <br/>
2. If User inputs title over 30 characters or task description over 300 characters <br/>
 2.1 System displays error and returns to step 1 <br/>
3. If User leaves title blank <br/>
 3.1. System returns to step 1 <br/>
3. If User adds problem while offline</br>
 3.2 System synchronizes the change when connectivity regained <br/>


### Use Case 5 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | addRecord  |
| User Stories  | 01.05.01, 02.02.01, 02.03.01, 02.04.01, 02.05.01, 02.06.01, 02.08.01, 0.8.01.01  |
| Participating Actor(s)  | Patient  |
| Goal  | Create a new record for an existing problem  |
| Trigger  | User selects add icon after inputting record information  |
| PreCondition  | User enters selective information and clicks create record button  |
| PostCondition  | On success, go to record page view with user’s added entry  |

#### Basic flow: <br/>
1. The system displays text fields for record title, comment as well as input fields for photos, geolocation, and body location <br/>
2. User inputs record information into text fields and adds photos, geolocation, and body location if wanted and select create record <br/>
3. System returns user to record page view and shows created record in the list with timestamp of when it was created <br/>

#### Exceptions : <br/>
3. If User adds record while offline <br/>
 3.2 System synchronizes the change when connectivity regained <br/>

### Use Case 6 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | AddPhotoForRecord  |
| User Stories  | 09.01.01, 09.01.02, 09.03.01  |
| Participating Actor(s)  | Patient   |
| Goal  | add a photo for a record |
| Trigger  | user selects camera icon to access the camera and takes a picture  |
| PreCondition  | get the access for using camera and gallery  |
| PostCondition  | open the camera, allow the user to take a photo, and save the photo  |

#### Basic Flow:<br/>
1. User press the button for taking photo<br/>
2. The application gets the permission of user’s camera and gallery<br/>
3. User open the camera and take a photo<br/>
4. System save the photo to the current record<br/>

#### Exceptions : <br/>
2. Permission denied <br/>
 2.1 goes to 2<br/>
3. Photo size too large <br/>
 3.1 goes to 3<br/>
4. Over 10 photos limit saved <br/>
 4.1 system displays error <br/>
 4.2 system goes back to record page  <br /> 

### Use Case 7 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | deleteRecordFromProblemList  |
| User Stories  | 01.04.01  |
| Participating Actor(s)  | Patient |
| Goal  | Deletes a new record in the existing problem   |
| Trigger  | Swipe right on record (to delete)  |
| PreCondition  | There exists a record such that it can be edited and the user swipes right  |
| PostCondition  | The problem list is updated with selected problem deleted  |

#### Basic Flow:<br/>
1. The user selects the delete option for an existing record<br/>
2. The application prompts the user whether he really wants to delete it or not<br/>
3. User confirms to delete<br/>
4. The application updates the database<br/>
5. The application shows the updated list of records<br/>

#### Exceptions : <br/>
4. If the user deletes the record offline <br/>
 4.1. The application synchronizes the change when connectivity regained


### Use Case 8

| Category  | Details |
| ------------- | ------------- |
| Name  | editRecordInProblemList  |
| User Stories  | 08.01.01, 01.03.01  |
| Participating Actor(s)  | Patient  |
| Goal  | edit an existing record to an existing problem  |
| Trigger  |  swipe left on record (to edit) |
| PreCondition  | There exists a record such that it can be edited and user swipes left  |
| PostCondition  | Edited record is in the problem list |

#### Basic Flow:<br/>
1. User select the edit option for an existing record<br/>
2. The application shows the user interface for EditRecord<br/>
3. User makes change to title/comment/date/geo-location/body location/photo<br/>
4. User presses the save button<br/>
5. The application updates the database<br/>
The application shows the updated record<br/>

#### Exceptions : <br/>
3.1 TextTooLong<br/>
 3.1.1 the application shows the toast message indicating the new title or comment is too long<br/>
3.2 PhotoSizeTooLarge<br/>
 3.2.1 the application shows the toast message indicating the new photo is invalid<br/>
5. If the user edits the record offline<br/>
 5.1. The application synchronizes the change when connectivity regained

### Use Case 9

| Category  | Details |
| ------------- | ------------- |
| Name  | EditUserProfile |
| User Stories  | 03.02.01  |
| Participating Actor(s)  | Patient |
| Goal  | update user contact information  |
| Trigger  | User selects person icon to edit their profile  |
| PreCondition  | user is logged in  |
| PostCondition  | user data updated and saved  |

#### Basic Flow:
1. User clicks the edit button in his profile<br/>
2. The app goes to the sign up UI filled with current user info<br/>
3. User makes changes to his profile<br/>
4. User clicks the save button<br/>
5. The app updates the database <br/>
6. The app shows the updated user profile<br/>
#### Exceptions : <br/>
3. user id exists, Name/Email/PhoneNumber contains inappropriate characters<br/>
 3.1. the app shows the toast message indicating which component is invalid<br/>

### Use Case 10

| Category  | Details |
| ------------- | ------------- |
| Name  | SlideShowRecordPhotos |
| User Stories  | 02.10.01, 09.02.01 |
| Participating Actor(s)  | Patient or Care provider  |
| Goal  | Open slideshow of photographs for the current record   |
| Trigger  | User selects photo library to view slideshow  |
| PreCondition  | user is viewing a specific record  |
| PostCondition  |  slideshow of old photos is opened  |

#### Basic Flow:<br/>
1. System shows all photos related to the medical problem <br/>
2. When user clicks on a “View Slideshow button” a slideshow of photos appears ordered by date when the photos were taken <br/>
#### Exceptions : <br/>
2. The photo library is empty <br/>
 2.1. Slideshow button when clicked will produce an error message: ”There are no photos” <br/>

### Use Case 11

| Category  | Details |
| ------------- | ------------- |
| Name  | AddBodyLocationForRecord |
| User Stories  | 11.01.01, 11.02.01, 11.03.01, 11.04.01 |
| Participating Actor(s)  | Patient |
| Goal  | Add a body location for a record  |
| Trigger  | After taking a photo, the cut-out-doll view shows up  |
| PreCondition  | click on the cut-out-doll image   |
| PostCondition  | pin the photo on the body location |

#### Basic Flow: <br />
1. The system displays the cut out doll view of the body  <br />
2. The user selects the location where the record would be located <br />
3. The record is updated with the body location  <br />
4. The system returns back to the previous page <br />


### Use Case 12 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | searchByKeyword  |
| User Stories  | US 04.01.01, US 12.01.01 |
| Participating Actor(s)  | Patient   |
| Goal  | User finds entries containing specified keywords |
| Trigger  | User enters keywords into the search bar and selects search button or enter  |
| PreCondition  | User knows what keywords they want to search for |
| PostCondition  |  On success, list of problems and records containing user’s inputted keywords are displayed as entries in a list |

#### Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list <br/>
#### Exceptions : <br/>
3. No record matches the keyword <br/>
 3.1. User rerouted back to the search screen to search again <br/>

### Use Case 13 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | searchByGeolocation   |
| User Stories  | US 04.02.01, US 12.01.01 |
| Participating Actor(s)  | Patient |
| Goal  |  User finds entries containing specified keywords and near the specified geolocation   |
| Trigger  | User inputs geolocation and keywords into search bars and selects search  |
| PreCondition  |User knows what keywords they want to search for and search is specified to Geolocation|
| PostCondition  |On success, list of problems and records containing user’s inputted keywords and near the specified geolocation are displayed as entries in a list   |

#### Basic Flow: <br/>
1. The system displays a text field for the user to input keywords <br/>
2. The user specifies type of search as geolocation, enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list with entries near the specified geolocation<br/>
#### Exceptions : <br/>
3. No record matches the keyword and/or no entry near the geolocation with those keywords found <br/>
 3.1. User rerouted back to the search screen to search again <br/>

### Use Case 14 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | SearchByBodyLocation  |
| User Stories  | US 04.03.01, US 12.01.01  |
| Participating Actor(s)  | Patient  |
| Goal  | User finds entries containing specified keywords and near the specified body part location |
| Trigger  | User inputs body part location and keywords into search bars and selects search  |
| PreCondition  | User knows what keywords they want to search for and search is specified to Body Location  |
| PostCondition  | On success, list of problems and records containing user’s inputted keywords and near the specified body part location are displayed as entries in a list |

#### Basic Flow: <br/>
1. System displays a text field for user to input keywords <br/>
2. User specifies type of search as body part location, enters keywords and clicks search icon or Enter <br/>
3. Systems displays the results of the keyword search as a list with entries near the specified body part location<br/>
#### Exceptions : <br/>
3. No record matches the keyword and/or no entry near the body location with those keywords found <br/>
 3.1. User rerouted back to the search screen to search again <br/>

### Use Case 15

| Category  | Details |
| ------------- | ------------- |
| Name  | AddGeoLocationForRecord  |
| User Stories  | 10.01.01  |
| Participating Actor(s)  |  Patient |
| Goal  | Add current location using google maps API for where you recorded that record  |
| Trigger  | Toggle on “add location” when adding a new record |
| PreCondition  | Record is being created/edited  |
| PostCondition  | Record has a location   |
 
#### Basic Flow: <br />
1.The system displays a Textfield as well as a map view  <br />
2.The user selects the location on the map or enters coordinates <br />
3.The record is updated with the location  <br/>
4. The system returns back to the previous page <br />
#### Exceptions : <br/>
2. The user wants to select a location that doesn’t exist<br/>
 2.1. The system responds with an error message and prompting the user to find another location for the record <br/>

### Use Case 16 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | careProviderNavigateAPatientProblemOrRecord |
| User Stories  | 07.01.02  |
| Participating Actor(s)  | Care Provider  |
| Goal  | see all the problems for a patient  |
| Trigger  | care provider logged in and selects a specific patient (and problem) |
| PreCondition  | care provider has a patient  |
| PostCondition  | go to the related info for a patient |

#### Basic Flow: <br/>
1. The System displays a search field and a listview of all the patients that are registered to the user.<br/>
2. The user either searches the patient by name  or selects from the list<br/>
3. The system displays all the problems history of the selected patient<br/>
4. Care provider selects a problem <br/>
5. The system displays the details of the patient’s problem <br/>
#### Exceptions : <br/>
2. The User searches a name that is not registered in the database. <br/>
 2.1. The System displays a “no results found” message. <br/>

### Use Case 17 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | careProviderAddPatients  |
| User Stories  | 07.01.01, 03.06.01  |
| Participating Actor(s)  | care provider  |
| Goal  | Add Patients to a care provider  |
| Trigger  | care provider logged in and selects plus icon to add patient  |
| PreCondition  | care provider viewing list of their patients  |
| PostCondition  | patient added to care provider’s patients  |

#### Basic Flow: <br/>
1. The user clicks on the add button <br/>
2. The System opens new page and displays text fields for the user to fill <br/>
3. The User fill the mandatory text fields with patient information / code and clicks the save icon.<br />
4. The system registers the patient to the database and add the patient to the care provider's list of patients.<br />
5. The system returns back to the previous page <br />
#### Exceptions : <br/>
3. The User doesn’t enter the mandatory information, the patient is already registered, or not found. <br/>
 3.1 The system displays a message to enter the information and highlights the text field. <br/>
 3.2 The system displays a message stating the patients is already registered. <br/>
 3.3 The system displays a message stating the patients is not found.<br/>
	

### Use Case 18

| Category  | Details |
| ------------- | ------------- |
| Name  | careProviderAddComments  |
| User Stories  |  07.01.03 |
| Participating Actor(s)  | care provider  |
| Goal  | Add comment to patients problems  |
| Trigger  | User selects plus icon on patient problem to add a comment  |
| PreCondition  | Care provider selects patient problem  |
| PostCondition  | Care provider comments on the problem   |

#### Basic Flow: <br/>
1. The System displays a search field and a listview of all the patients that are registered  to the user.<br/>
2. The user either searches the patient by name  or selects from the list<br/>
3. The system displays all the problems history of the selected patient<br/>
4. The user selects the problem.<br/>
6. The user clicks the add record button to add a new record to the selected problem<br/>
7. The system displays a new page with text fields for the user to enter the comment.<br/>
8. The user enters a new comment and clicks the save icon. <br/>
9. The system updates the database with the new record and timestamp and returns to the previous page. <br/>
#### Exceptions : <br/>
2. The User searches a name that is not registered in the database. <br/>
 2.1. The System displays a “no results found” message. <br/>
7. The user submits an empty Title field.<br/>
 7.1 The system displays a message to enter the information and highlights the required text field.<br/>

### Use Case 19 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | getContactInfoByUsername  |
| User Stories  | 03.03.01  |
| Participating Actor(s)  | Patient or Care Provider  |
| Goal  | Display contact information for a specific username |
| Trigger  | User selects a username |
| PreCondition  | There’s a username to be clicked on  |
| PostCondition  |Contact information for that username is displayed  |


#### Basic Flow: <br/>
1. When the app starts, the system displays all the problems or patients listed. <br/>
2. The user clicks on the problem or the patients from the list.  <br/>
3. The associated contact info of the care provider or the user is shown.  <br/>

### Use Case 20 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | setNotificationFrequency   |
| User Stories  | 02.09.01  |
| Participating Actor(s)  | Patient  |
| Goal  | in case they forget about taking a photo, set a reminder  |
| Trigger  | Notification toggled in add comment or edit |
| PreCondition  | get notification access  |
| PostCondition  | notification shows up every certain days   |

#### Basic Flow: <br/>
1. The patient starts at setting page <br/>
2. The patient click Reminder frequency setting <br/>
3. The patient chooses frequency of notifications. <br/>
4. The patient clicks on set frequency. <br/>

### Use Case 21 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | deleteProblem |
| User Stories  | 01.04.01, 08.01.01  |
| Participating Actor(s)  | patient  |
| Goal  | Remove a problem  |
| Trigger  | User swipes right to delete or selects delete option in edit problem  |
| PreCondition  | Record exists and clicks the delete button  |
| PostCondition  | Problem and associated records get deleted   |

#### Basic Flow: <br/>
1. The patent clicks on a problem from the main menu.<br/>
2. The problem and its records show up. <br/>
3. The user clicks on delete problem at bottom of page. <br/>
4. The user is asked to confirm that they want to delete. <br/>
5. The problem is then deleted. <br/>
6. The patient is returned to the main menu displaying their other problems. <br/>

#### Exceptions : <br/>
3. If User deletes problem while offline <br/>
 3.2. The system synchronizes the change when connectivity regained </br>

### Use Case 22 <br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | editProblem  |
| User Stories  | 01.03.01, 08.01.01  |
| Participating Actor(s)  | Patient |
| Goal  | Edit a problem  |
| Trigger  | User swipes left or selects edit problem icon  |
| PreCondition  | Record exists and clicks the edit button |
| PostCondition  | Problem gets edited  |

#### Basic Flow: <br/>
1. The user clicks on the Edit button from the swipe control on the record list <br/>
2. The system displays a the record page with editable fields<br/>
3. User edits the fields they want to update<br/>
4. User clicks save button<br/>
5. System updates the record <br/>

#### Exceptions : <br/>
4. If User edits a problem while offline <br/>
 4.1 System synchronizes the change when connectivity regained <br/>

### Use Case 23<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | ViewPatientMap  |
| User Stories  | 10.02.01, 10.03.01  |
| Participating Actor(s)  | Care provider  |
| Goal  | view a map with marked locations of all records for a patient |
| Trigger  | User selects map icon option in the sidebar  |
| PreCondition  | select specific patient,  open sidebar  |
| PostCondition  |  display a map with all the patient’s record’s locations  |

#### Basic Flow: <br/>
1. User opens sidebar with a patient selected, and clicks view map button<br/>
2. System displays a map page with icons indicating the patient's record locations<br/>
3. User clicks back button<br/>
4. System returns home with that patient selected<br/>

#### Exception: <br/>
2.The patient has no record <br/>
 2.1 The system displays a no record message <br/>


### Use Case 24<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | ViewRecord  |
| User Stories  | 02.01.01  |
| Participating Actor(s)  | Patient and Care provider |
| Goal  | View records for a given problem |
| Trigger  | The user selects a problem from the list |
| PreCondition  | There are problems with records for the user to select  |
| PostCondition  | The user is able to successfully view the records  |

#### Basic Flow: <br/>
1. User logged in and on problemList page that displays problems<br/>
2. User selects a specific problem entry<br/>
3. System displays all the records associated with that problem<br/>

#### Exceptions : <br/>
2. If User doesnt have a problem to select<br/>
 2.1 System displays a blank list<br/>

### Use Case 25<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | View Patient  |
| User Stories  | 06.01.01  |
| Participating Actor(s)  | Care Provider  |
| Goal  | The care provider should be able to view the list of patients |
| Trigger  | The care provider wants to view patients  |
| PreCondition  | The app opens up displaying the patient list  |
| PostCondition  | The care provider successfully views the patient   |

#### Basic Flow: <br/>
1. The care provider logs in <br/>
2. The system displays a list of patient assigned to the care provider <br/>
3. The care provides views the patients <br/>

#### Exceptions : <br/>
2. The care provider has no patients assigned <br/> 
 2.1 They system displays an empty list <br/>

### Use Case 26<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | View Photograph  |
| User Stories  | US 09.02.01   |
| Participating Actor(s)  |  Care Provider or Patient  |
| Goal  | To view any attached photographs for a record  |
| Trigger  | The care provider selects the record of the patient  |
| PreCondition  | There should be a record associated with the patient problem   |
| PostCondition  | The care provider successfully views the photograph |

#### Basic Flow: <br/>
1. The care provider selects the record of the patient <br/>
2. The system displays record info <br/>
3. Care provider navigates to the location of the photograph and views the photograph <br/>

#### Exceptions : <br/>
1. There is no record assigned <br/> 
 1.1. The system displays a message that states there are no records <br/>
2. The record info has no photo attached to it <br/>
 2.1 The system just displays the record info without a photo <br/>


### Use Case 27<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | Upload Photo  |
| User Stories  | US 11.01.01  |
| Participating Actor(s)  | Patient |
| Goal  | To be able to upload front and back body-location photos to indicate location |
| Trigger  | The user creates or selects the record to which the photos should be added to  |
| PreCondition  | There should be a record or the user should create a new record |
| PostCondition  |  The user has been able to upload front and back body-location photos. |

#### Basic Flow: <br/>
1. The user chooses a record. <br/>
2. The system displays record info <br/>
3. The user uploads front and back body-location <br/>
4. The system successfully update it. <br/>

#### Exception : <br/>
1.There is no record <br/> 
 1.1. The user selects or creates a record<br/>
3.Unable to upload a photo because of size <br/>
 3.1 User chooses another photo to upload again <br/>

### Use Case 28<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | ViewBodyLocationPoint  |
| User Stories  | US 11.04.01 |
| Participating Actor(s)  | Patient  |
| Goal  | To show the patient the part of the body they want  |
| Trigger  | The patient wants to view a specific location on their body   |
| PreCondition  |There should be a clear indicator of a point |
| PostCondition  | The user successfully views the part of the body location|

#### Basic Flow: <br/>
1. The users selects the record <br/>
2. The system displays the body location with a point on the body<br/>


#### Exception : <br/>
1. There is no record <br/> 
 1.1 The system displays a message that states "there is no record"<br/>


### Use Case 29<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | ChooseBodyLocation  |
| User Stories  | US 11.05.01 |
| Participating Actor(s)  | Patient  |
| Goal  | To show the patient a set of options for the body location to associate with their record/photo  |
| Trigger  | The patient wants to associate a body location with their entry   |
| PreCondition  |The user has a photo or record they wish to associate |
| PostCondition  | The user successfully assigns the body location to their entry|

#### Basic Flow: <br/>
1. The users creates a record <br/>
2. The user uploads a photo<br/>
3. The system displays options for body location to associate with the record<br/>
4. The user chooses a body location<br/>
5. The system associates the location with the photo/record<br/>


### Use Case 30<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | AddBodyLocationPhoto  |
| User Stories  | US 11.06.01, US 11.09.01 |
| Participating Actor(s)  | Patient  |
| Goal  | To be able to add body location photos to entries  |
| Trigger  | The patient wants to upload body location photos   |
| PreCondition  |The patient has a record to add photos to, and the system has access to the user's camera/gallery |
| PostCondition  | The user successfully adds photos to the record |

#### Basic Flow: <br/>
1. The users selects the record <br/>
2. The system displays the record details<br/>
3. The patient selects an option to add body location photos<br/>
4. The system prompts the user to take or select a photo<br/>
5. The user chooses the photos to upload<br/>
6. The system saves the photos into the record locally (and remotely)<br/>

#### Exception : <br/>
1. There is no record <br/> 
 1.1 The system displays a message that states "there is no record"<br/>
5.Unable to upload a photo because of size <br/>
 5.1 User chooses another photo to upload again <br/>


### Use Case 31<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | RemoveBodyLocationPhoto  |
| User Stories  | US 11.07.01, US 11.09.01 |
| Participating Actor(s)  | Patient  |
| Goal  | To be able to remove body location photos from entries  |
| Trigger  | The patient wants to delete body location photos   |
| PreCondition  |The patient has a record with photos to delete |
| PostCondition  | The user successfully deletes the photos from the record |

#### Basic Flow: <br/>
1. The users selects the record <br/>
2. The system displays the record details<br/>
3. The patient selects body location photo(s)<br/>
4. The system displays the option to delete photos<br/>
5. The user chooses to delete<br/>
6. The system removes the photos from the record<br/>

### Use Case 32<br/>

| Category  | Details |
| ------------- | ------------- |
| Name  | LabelBodyLocationPhoto  |
| User Stories  | US 11.08.01 |
| Participating Actor(s)  | Patient  |
| Goal  | To be able to add a label to body location photos  |
| Trigger  | The patient wants to label their body location photos   |
| PreCondition  |The patient has a record with body location photos|
| PostCondition  | The user successfully labels the photo |

#### Basic Flow: <br/>
1. The users selects the record <br/>
2. The system displays the record details<br/>
3. The patient selects body location photo(s)<br/>
4. The system prompts displays the option to label photos<br/>
5. The user chooses to label<br/>
6. The system displays a text field for the user to create their label<br/>
7. The user enters the label they want<br/>
8. The system associates the label with the photo


#### Exception : <br/>
7. The user enters an empty label<br/>
 7.1 The system shows an error message and prompts the user to try again<br/>
