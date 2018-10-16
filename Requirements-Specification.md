USE CASES

Use Case Name: SignUp <br/>
Participating actor: patient/care provider <br/>
Goal: sign up<br/>
Trigger: open the app and select sign up<br/>
PreCondition: id, email, phone_number, type <br/>
PostCondition: signed up <br/>

Use Case Name: LogIn <br/>
Participating actor:  patient/care provider <br/>
Goal: log in to see the info <br/>
Trigger: open the app and select login <br/>
PreCondition: got an account already and input correct info <br/>
PostCondition: logged in and show the associated info <br/>

Use Case Name: AddProblem <br/>
Participating actor: patient <br/>
Goal: add a new problem<br/>
Trigger: click submit<br/>
PreCondition: click the add problem button <br/>
PostCondition: problem added, go to problem page view <br/>

Use Case Name: AddRecordForProblem <br/>
Participating Actor: patient<br/>
Goal: add a new record to an existing problem<br/>
Trigger:  click submit <br/>
PreCondition: click the add record button <br/>
PostCondition: record added, go back to updated problem <br/>

Use Case Name: AddPhotoForRecord <br/>
Participating Actor: patient <br/>
Goal: add a photo for a record<br/>
Trigger: click the addPhoto button <br/>
PreCondition: get the access for using camera and gallery <br/>
PostCondition: open the camera, allow user to take a photo, and save the photo <br/>


Use Case Name: DeleteRecordInProblemList <br />
Participating Actor: patient <br /> 
Goal: Deletes a new record in the existing problem <br /> 
Trigger: Swipe right on record (to delete) <br />
PreCondition: there exists a record such that it can be edited and the user swipes right <br />
PostCondition: the problem list is updated with <br />

Use Case Name: EditRecordInProblemList <br />
Participating Actor:  patient <br />
Goal: edit an existing record to a existing problem <br />
Trigger: swipe left on record (to edit) <br />
PreCondition: there exists a record such that it can be edited and user swipes left<br />
PostCondition: edited record is in the problem list <br /> 


Use Case Name: EditUserProfile <br />
Participating Actor:  patient <br/>
Goal: update user contact information <br/>
Trigger: click edit profile button <br />
PreCondition: user is logged in <br />
PostCondition: user data updated and saved <br />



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

Use Case Name: setNotificationFrequency <br/>
Participating Actor: patient<br/>
Goal: in case he forgets about taking photo, set a reminder<br/>
Trigger: go to settings<br/>
PreCondition: get notification access <br/>
PostCondition: notification shows up every certain days<br/>

Use Case Name: deleteProblem As a patient, I want to delete a problem of mine.<br/>
Participating Actor: patient<br/>
Goal: Remove a problem<br/>
Trigger: Viewing a problem’s record<br/>
PreCondition: Record exists<br/>
PostCondition: Problem and associated records get deleted<br/>
