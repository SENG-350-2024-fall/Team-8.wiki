# Use Case View

## Actors
*"Identify the actors using the application."*

## Use Case Diagram
*"Identify and model the use cases in a use case diagram."*

## Use Case Descriptions
*"Identify and model the use cases in a use case diagram. Document use cases textually using [this guideline and template](https://www.bredemeyer.com/pdf_files/use_case.pdf). (You should have at least as many use cases as you have group members. Otherwise, your system is likely too simple to get full marks.)"*

### Register
| Use Case      | Column 2       |
|----------------|----------------|
| Use Case| Row 3, Column 2|
| Description| Row 1, Column 2|
| Actors| Row 2, Column 2|
| Assumptions| Row 3, Column 2|
| Steps| Row 3, Column 2|
| Variations| Row 3, Column 2|
| Non-Functional| Row 3, Column 2|

### Log In
| Use Case      | Column 2       |
|----------------|----------------|
| Use Case| Row 3, Column 2|
| Description| Row 1, Column 2|
| Actors| Row 2, Column 2|
| Assumptions| Row 3, Column 2|
| Steps| Row 3, Column 2|
| Variations| Row 3, Column 2|
| Non-Functional| Row 3, Column 2|

### Triage
| Use Case      | Column 2       |
|----------------|----------------|
| Use Case| Row 3, Column 2|
| Description| Row 1, Column 2|
| Actors| Row 2, Column 2|
| Assumptions| Row 3, Column 2|
| Steps| Row 3, Column 2|
| Variations| Row 3, Column 2|
| Non-Functional| Row 3, Column 2|

### View Current Load
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC05 - View current ED load|
| Description    | People who feel that they need to visit an ED will be able to use Mister Ed to understand the current load of EDs in their area. <br>__Sources__ [Project Idea]|
| Actors         | Patient (Primary)<br>ED Database (Secondary)|
| Assumptions    | The database is successfully updated when a patient has an ED appointment<br>The patient enters a valid ED location<br>The ED location supports showing the current load|
| Steps          | <ol><li>The patient clicks the “Capacity” tab on the “Mister ED” interface</li><li>The patient enters the location of a valid ED into “Mister ED”</li><li>The database sends capacity information to “Mister ED” </li><li>“Mister ED” displays the current load as an estimated wait time.</li></ol> |
| Variations     | __#1.__ “Mister ED” may be accessed as a website or a mobile phone application|
| Non-Functional | __Performance:__ the system must return an estimated wait time within 500 milliseconds of receiving a request from a patient<br>__Portability:__ this feature must be available on Android and iOS.<br>__Usability:__ the “capacity” page must be visible from the homepage of the website/app.<br>__Availability:__ the check availability feature must be available 99.90% of the year|
| Issues         | How will the estimated wait time be calculated?<br>What must ER operators do to facilitate this feature?<br>Will the wait time refresh to reflect changes in wait times and, if so, how often?|

### Notify Patient
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC06 - Notify Patient|
| Description    | Patients who can safely be triaged virtually but still need to visit the ED can wait from the comfort of their home and will be notified to come in when it is time to see them. Patients who need to be triaged in person are asked to attend but can then return to their homes until it is time to see them.<br>__Sources__ [Project Idea]|
| Actors         | Patient (Primary)<br>Clinician (Secondary)|
| Assumptions    | The patient has created a “Mister ED” account.<br>The patient is signed into their “Mister ED” account.<br>The appointment is booked correctly.|
| Steps          | <ol><li>Patient completes triage</li><li>IF in person THEN<ol><li>The clinician enters an available appointment time into the database</li><li>ELSE The patient opens “Mister ED”</li><li>The patient selects an available appointment time via “Mister ED”</li></ol></li><li>At 60 minutes, 30 minutes, and 10 minutes before the appointment time, “Mister ED” notifies the patient of their appointment</li></ol> |
| Variations     | __1#__ The patient may complete a triage in-person (to return later for their appointment) __or__ the patient may complete a triage online|
| Non-Functional | Portability: this feature must be available on Android and iOS.<br>__Configurability:__ The frequency of notifications must be configurable from the suggested 60, 30, and 10 minutes before an appointment.<br>__Configurability:__ The type of notification must be configurable (e.g. as a push notification or alert on mobile devices)|
| Issues         | How will patients be alerted for missed appointments?<br>How will the appointment booking work?|

### Contact Nurse Hotline
| Use Case      | Column 2       |
|----------------|----------------|
| Use Case| Row 3, Column 2|
| Description| Row 1, Column 2|
| Actors| Row 2, Column 2|
| Assumptions| Row 3, Column 2|
| Steps| Row 3, Column 2|
| Variations| Row 3, Column 2|
| Non-Functional| Row 3, Column 2|

### Patient History
| Use Case      | Column 2       |
|----------------|----------------|
| Use Case| Row 3, Column 2|
| Description| Row 1, Column 2|
| Actors| Row 2, Column 2|
| Assumptions| Row 3, Column 2|
| Steps| Row 3, Column 2|
| Variations| Row 3, Column 2|
| Non-Functional| Row 3, Column 2|