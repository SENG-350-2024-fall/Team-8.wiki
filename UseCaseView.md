# Use Case View

## Actors
Nurses

Doctors

Administrators

EMTs

Patients

Database

## Use Case Diagram
*"Identify and model the use cases in a use case diagram."*

![Admin Use Case Diagram](http://www.plantuml.com/plantuml/png/TP1FQm8n4CNl-HJ3tXN_Lug88jxQ8aXx3vjn7PfD93DBMqg_UtUjQw9BRozvl-IzcHMB3bALLYcB1m7n4AWu2XWAc0jvftGkFa2sDYMv33I3Dghnj2iiGlPCB1XWQpBuLW0LOwwvljy4r8AmpdDVEJa_VDqCKyAWnGunIeadNv2x6ECxmrVjaqdgl15-m2xu0rcy-DERMiUwzpKKTXXAOYRl-4BFKdfhIDhVMk2X4xV_Oi4Iwb8jC-ymN9rEFWW8vUzuNSVWffhrZF-0DulRepDG8hCki0L6dSGNBtIWN4iot72ibFfHsa2ljspEKOwY74SvYN8QvKpLQu3--HOUOR70Jq5dUBcCp3n96IGwvZHjcj6W_mVT_QHMjQXA-mi0)

![Doctor Use Case Diagram](https://www.plantuml.com/plantuml/png/TP3RQiCm38Rl_HGYzzq3Z58AQs637GQ5tGRZA8d0jO8jxy3Oky-9ryrPsYlR_q78tpQ8zXAFLbbi1OJ1KzSBDEJH2B5J2a0ROG_LZiUp0XsWcQvAZI7jEejGFL0GzB3VLV2f0690eqFINmZVuDbpInQdxciIwY4BPN3VaCo2c8HpmNlkuCvD4SjTJUw_-HJbr-KeYsqEfiScbkk47sMvk1P29t1BGTX_51_8HjrdOr5yPA6MZ1uPXh-QA-MoTCDEj14un65Wd_StMQj3rfJwKYgJXzLgCmTPFc1zDODt3UirlWkw9cmsnOGJldoaredOnS8SrkoLwcV9N9orv56uYxzlqu1ujDy0)

![Nurse Use Case Diagram](http://www.plantuml.com/plantuml/png/RP9lxz8m4CUVzrLSU8uH10HZ30WaclY7WFgywOxHiBMplKQ9uRrxwtuiMySplljyUdTSk_Oa7OMo40MU2SY2q_c58DCE5MbhH2NLLUO81wTBwMxmJm18HTR1w5jm7aSWFPZwbxWBKP-I9YyGHb-r9tImtqMZn8oFyjdWKKdFV6iDSI4uXQgoZgBrSpkfdKwLZL8sc8PAfMBxJf4Zvh5Dv9ijd-_pNnh_yEZsh0jidMdVsMUQ1iwRlhF30Wa7rgnlVR4vV0_KulaGVpOjNJmRLP96G_19UxBkrhfldxWdTS4iTAPPidGNa2oGjwiDbVXOObMbI_pXjCnVoXouJFBNjQyagGiSyNT0JwstwdiVhRr2qYrwazTnBduTJOBthve-y0wqKKN8q4UqUaf4l396pRqmmh-49lDzC4l0uW7c7I3YGuLn_TZ77u2dUNpXnF8WJvEyIFAocm_3l4eoxo9-uDnSwvhd2cNn7m00)

![Patient Use Case Diagram](https://www.plantuml.com/plantuml/png/TP7TQkCm48Nlvoc6t6U9u_o4PLco984jf6teJ--5F745jkHA8zfI-kwLOvlQQc8OO-Py7iwSMJiMbdrPG457HZPeLVxCc2bBafNH04AoiJWw25QaUOJ2OTLy0q1D2PqNXADhvPWixhOdfAGCFm0GUyG_AOrlHmWfWuxXyOwaS47UM19CsASUDycGULBqYWThZggWbfWEYLscE2BI8R6bWfWYPZPazYR7Mz-PcFyKhtIhBSuORBF2_ygniU_TAhNJppYJgZ9ASqbTBbKLv_9WbSWxdykXTaSldXpZW4dICvvk3AkZag8-QiTDJeOGeNy5erb8ndiVd5dkq0JYWHjlRRtateYifLOGrWim_lbL7mP_ezAoy1avgDf8nkE_jGIX6YeD5BqnwSnzDsUzvl3F1OHgeFb5A9b6ZLKCf52_cZdBopwJ96vCO4qwysNn1G00)

![EMT Use Case Diagram](https://www.plantuml.com/plantuml/png/TSzBImCn50NWVNx5OLRjee9zk71HAhRWmeAKwZwcr-c5JAAvDpuG_xip4YJus8IJSxuiiXArINFdZQS7XKOaRe-A0oTooZ4OwpGcD9ljle4LKATcc6neFQ7PiYWbRDODtWsGXPoLlh-EBOUl1xUNfp-6cBKiqtgvOth1ZLMceBXYqPZUYflzSll4jYNiIB9NAMnUinqvucV2ckNHgZlszYcJQB6BsdwRY-u-UniS5NLcFWnrYibaENoaojCgByoefsESB37gR-DpqAjIECZGp_xfvt_rg_xCdVy4)

@startuml
left to right direction
actor "EMT" as emt
rectangle "Mister ED" {
  usecase "Login" as UC1
  usecase "Logout" as UC2
  usecase "View Patient History" as UC3
  usecase "View Triage Results" as UC4
  usecase "Receive Dispatch Request" as UC5
  usecase "Dispatch Ambulance" as UC6
}
emt --> UC1
emt --> UC2
emt --> UC5
(UC6) .> (UC5): extends
(UC3) .> (UC5): extends
(UC4) .> (UC5): extends
@enduml


## Use Case Descriptions
*"Document use cases textually using [this guideline and template](https://www.bredemeyer.com/pdf_files/use_case.pdf). (You should have at least as many use cases as you have group members. Otherwise, your system is likely too simple to get full marks.)"*

### Template
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC00 - Template|
| Description    | Description<br>__Sources:__ |
| Actors         | Actor1 (Primary)<br> Actor2 (Secondary)|
| Assumptions    | Assumption1<br>Assumption2|
| Steps          | <ol><li>Step1</li><li>Step2</li><li>Step3</li></ol>|
| Variations     | __1#__ Variation of Step1|
| Non-Functional | __Keyword:__ Description|
| Issues         | Issue1?<br>Issue2?|

### Create Account
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC01 - Create Account |
| Description    | Create an account in the Mister ED System to gain access to its features. <br>__Sources: [Project Idea]__ |
| Actors         | Patient **or** Admin as USER|
| Assumptions    | <ul><li>User has internet and a device to access the app </li><li>User does not currently have an active account in the system</li></ul>|
| Steps          | <ol><li>User clicks ‘Register’</li><li>User enters details for registration (legal name, DOB, health #, address, contact info, email/password, role)</li><li>User clicks ‘Finish’</li><li>User clicks confirmation link sent to email</li><li>User is shown successful registration message and redirected to login page</li></ol>|
| Variations     | __1#__ Admins can create different account types with different permissions (Doctor, Nurse, Admin etc…) <br> __2#__ If any required field is left blank, ‘Finish’ button is not available <br> __3#__ User gets an error since account is already in system|
| Non-Functional | __Usability:__ Should feel familiar and look similar to other registration pages patients may have used before. <br> __Availability:__ Should have less than 6 minutes downtime per year (99.999% availability) since this is a critical medical system.|
| Issues         | Is this all the information that is legally required? <br> Should the patient need to submit a photo ID to confirm who they are?|

### Log In
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC02 - Log In|
| Description    | The user logs in to the system to access system features. <br> __Sources: [Project Idea]__ |
| Actors         | Patient, Doctor, Nurse, Admin, **or** EMT as USER|
| Assumptions    | <ul><li>User has internet and a device to access app</li><li>User already has an account in the system</li><li>User is logged out</li></ul>|
| Steps          | <ol><li>User opens the app and clicks ‘Login’</li><li>User enters their credentials (username/email and password) into the relevant fields</li><li>User clicks 'Login’ button</li><li>User receives a code in their email</li><li>User enters code in the app</li><li>User is shown successful login message and redirected to their homepage</li></ol>|
| Variations     | __2#__ If any required field is left blank, ‘Login’ button is not available <br> __3#__ If username/email or password is incorrect, login is not completed successfully and an error message is shown <br> __4#__ User receives a code as a text to their phone|
| Non-Functional | __Usability:__ Should feel familiar and look similar to other login pages patients may have used before. <br> __Availability:__ Should have less than 6 minutes downtime per year (99.999% availability) since this is a critical medical system.|
| Issues         | N/A |

### Log Out
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC03 - Log Out|
| Description    | Log out a user who is currently logged in to the Mister ED System. <br>__Sources:[Project Idea]__ |
| Actors         | Patient, Doctor, Nurse, Admin, **or** EMT as USER|
| Assumptions    | <ul><li>User has internet and a device to access app</li><li>User has an active account</li><li>User is already logged into the system</li></ul>|
| Steps          | <ol><li>User clicks ‘Log Out’</li><li>User returns to the homepage</li></ol>|
| Variations     | N/A |
| Non-Functional | __Usability:__ Should feel familiar and look similar to other login pages patients may have used before. The log out button should not be obscured. <br> __Performance:__ Home page is displayed within 5 seconds of clicking log out button. <br> __Availability:__ Should have less than 6 minutes downtime per year (99.999% availability) since this is a critical medical system.|
| Issues         | N/A |

### View Profile
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC04 - View Profile|
| Description    | The user can view their profile information and account settings.<br>__Sources: [Project Idea]__ |
| Actors         | Patient, Doctor, Nurse, Admin, **or** EMT as USER|
| Assumptions    | <ul><li>User is already logged into their account</li></ul>|
| Steps          | <ol><li>User clicks the profile icon</li><li>User clicks profile information</li><li>The system displays the profile information</li></ol>|
| Variations     | __1#__ Admins, Nurses, Doctors and EMTs can view other users profiles as well <br> __2#__ User clicks account settings|
| Non-Functional | __Performance:__ Must display the profile information and account settings within 2 seconds of the user clicking the profile icon. <br> __Usability:__ The user interface should be intuitive, and the profile and account settings should be accessible within 3 clicks or less.<br> __Data Privacy:__ The system must comply with data privacy regulations to ensure the protection of sensitive profile information.<br> __Availability:__ This functionality should have an uptime of 99.9%, except for scheduled maintenance.|
| Issues         | What kind of account settings does a medical app need/want?|

### Edit Profile
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC05 - Edit Profile |
| Description    | The user updates their Mister ED profile.<br>__Sources: [Project Idea]__|
| Actors         | Patient, Doctor, Nurse, Admin, **or** EMT as USER |
| Assumptions    | <ul><li>User is already logged into their account</li></ul>|
| Steps          | <ol><li>User clicks the profile icon</li><li>User clicks profile information</li><li>User makes changes to the fields</li><li>User submits the updated changes</li></ol>|
| Variations     | __1#__ Admin can edit other user profiles <br> __2#__ Patient clicks account settings |
| Non-Functional | __Performance:__ The system must reflect changes to the user's profile within 2 seconds of submission. <br> __Usability:__ The system should provide real-time feedback on input errors before submitting the changes. <br> __Security:__ Proper authentication is required for editing a profile. <br> __Data Integrity:__ The system must ensure that data changes reflect accurately across all related systems or interfaces after submission.|
| Issues         | Which fields can be changed?<br>Are some fields uneditable and require admin assistance? |


### Delete Account
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC06 - Delete Account |
| Description    | The user deletes their account.<br>__Sources: [Project Idea]__|
| Actors         | Admin **or** Patient as USER |
| Assumptions    | <ul><li>User is already logged into their account</li></ul> |
| Steps          | <ol><li>User navigates to their profile</li><li>User clicks ‘Delete Account’</li><li>System asks for confirmation</li><li>User clicks ‘Yes’</li><li>System deletes the account</li></ol> |
| Variations     | __1#__ Admin can navigate to another user's profile and initiate the process on their behalf |
| Non-Functional | __Usability:__ Users must be made aware that deleting their account is permanent. <br> __Usability:__ Deleting accounts should be straightforward. <br> __Security:__ Only administrators and patients should be able to delete accounts. |
| Issues         | Should there be an option to disable the account? |


### Change Account Permissions
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC07 - Change Account Permissions |
| Description    | The user can change the account permissions and account type.<br>__Sources: [Project Idea]__|
| Actors         | Admin as USER |
| Assumptions    | <ul><li>User has admin privileges</li><li>User is on the accounts profile page</li></ul>|
| Steps          | <ol><li>User clicks ‘Change Permission’</li><li>System displays a pop-up with the different account options</li><li>User chooses which account type and access level is appropriate</li><li>User clicks ‘OK’</li><li>System changes the account</li></ol> |
| Variations     | N/A |
| Non-Functional | __Performance:__ Changes should be validated within seconds after completion. |
| Issues         | N/A |


### View Logs
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC08 - View System Logs |
| Description    | The user can view system logs.<br>__Sources: [Project Idea]__|
| Actors         | Admin as USER |
| Assumptions    | N/A |
| Steps          | <ol><li>User clicks on the system tab to bring up the system view</li><li>System displays system metrics and logs with their status</li><li>User clicks on individual log entry to get more detail</li><li>System displays more information about the specific log entry</li></ol> |
| Variations     | N/A |
| Non-Functional | __Performance:__ The system must display log history in 2 seconds. <br> __Data Integrity:__ System log history must be backed up to prevent data corruption. <br> __Security:__ System data must be encrypted. |
| Issues         | N/A |


### View Patient History
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC09 - View Patient History |
| Description    | The user has access to all prior ED visits and triage assessments that were conducted using the Mister ED system.<br>__Sources: [Project Idea]__|
| Actors         | Patient, Doctor, EMT **or** Nurse as USER |
| Assumptions    | <ul><li>User has internet and a device to access app</li><li>User has an active account</li><li>User is already logged into the system</li><li>User has correct authorization</li></ul> |
| Steps          | <ol><li>User clicks ‘Patient History’</li><li>System fetches patient history from the database</li><li>User views a list of prior health assessments conducted using the system</li><li>User selects one of these assessments</li><li>User views the health assessment that was worked on by a medical staff member (nurse, doctor, etc.)</li></ol> |
| Variations     | __1#__ Doctor, EMT and Nurse have access to the patient history for all users <br> __2#__ There are no prior health assessments conducted using the system |
| Non-Functional | __Performance:__ The system must retrieve and display the patient’s history within 3 seconds of the user clicking the ‘Patient History’ button. <br> __Usability:__ The system will have a filter/search bar for quick searching of specific assessments. <br> __Security:__ Proper authorization is required for viewing past assessments. <br> __Availability:__ This functionality should have an uptime of 99.9%, except for scheduled maintenance. |
| Issues         | What exactly is in the health assessment?<br>Is the health assessment a report of the triage?<br>Does it also contain a doctor report if the patient had an ED visit? |


### Request Triage
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC10 - Request Triage |
| Description    | The user is able to request a virtual triage within the Mister ED system.<br>__Sources: [Project Idea]__|
| Actors         | Patient as USER |
| Assumptions    | <ul><li>User is already logged into the system</li></ul> |
| Steps          | <ol><li>User clicks ‘Request Triage’</li><li>User selects a hospital</li><li>User waits in system queue for nurse availability</li></ol> |
| Variations     | __2#__ User inputs a location THEN <br> __2.1#__ System selects nearest hospital |
| Non-Functional | __Performance:__ Patient receives a confirmation within 2 seconds of clicking the ‘Request Triage’ button. <br> __Performance:__ The average time in the queue should not exceed 20 minutes, depending on nurse availability. <br> __Usability:__ Must provide real-time feedback on the patient’s position in the queue and estimated wait time for nurse availability. <br> __Availability:__ The triage request system should be available 99.99% of the time, with minimal downtime. <br> __Availability:__ Must be able to recover from failures (system crashes) automatically or via manual intervention without losing patient requests. |
| Issues         | Is there other information that would be required prior to triage? |


### Contact Support
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC11 - Contact Support |
| Description    | The patient is able to contact support for issues using the system.<br>__Sources: [Project Idea]__|
| Actors         | Patient as USER and Admin |
| Assumptions    | <ul><li>User has internet and a device</li><li>User has the app open</li></ul> |
| Steps          | <ol><li>User clicks ‘Contact Support’</li><li>User is shown a dialog box</li><li>User enters information regarding their issue and presses send</li><li>System generates a support ticket for admins</li></ol> |
| Variations     | __1#__ User clicks FAQ for common problems |
| Non-Functional | __Usability:__ The patient must be able to easily find and access ‘Contact Support’ from anywhere in the app. <br> __Maintainability:__ Must support easy modification of FAQs. |
| Issues         | N/A |


### Triage
| Title | Content|
|------------------|----------------------------------------------------------------|
| **Use Case** | UC17 - Triage<br>__includes:__ UC23 – Book Appointment <br>__includes:__ UC21 – Dispatch Request <br>__includes:__ UC14 – Request Triage<br>History [Created 09/30/2024] by Reid Williamson]|
| **Description**  | The patient can register virtually and undergo a “virtual triage” to determine whether they should visit the ER or follow another course of action (e.g., visiting a GP, taking over-the-counter medication, or contacting the nurse/clinician hotline). |
| **Actors** | Nurse (Primary) <br> Patient (Primary)                       |
| **Assumptions**  | The Patient and Nurse have a strong internet connection. <br> The Patient and Nurse are logged in. |
| **Steps**        | 1. Patient requests a triage <br> 2. Patient moves to the front of the triage queue <br> 3. Nurse contacts next patient in triage queue <br> 4. IF patient responds THEN: <br> &nbsp;&nbsp; 4.1. Nurse removes patient from queue <br> &nbsp;&nbsp; 4.2. Nurse performs a virtual triage on patient <br> &nbsp;&nbsp; 4.3. Nurse recommends a course of action for the patient <br> &nbsp;&nbsp; 4.4. IF patient needs to visit ER THEN: <br> &nbsp;&nbsp;&nbsp;&nbsp; 4.4.1. Book an appointment for the patient with notes on triage results <br> &nbsp;&nbsp;&nbsp;&nbsp; 4.4.2. Update patient history with notes on triage results <br> &nbsp;&nbsp; 4.5. ELSE IF patient needs immediate medical attention THEN: <br> &nbsp;&nbsp;&nbsp;&nbsp; 4.5.1. Send dispatch request with triage results to EMTs <br> 5. ELSE IF patient doesn’t respond for the first time THEN: <br> &nbsp;&nbsp; 5.1. Send patient back 5 places in the queue <br> 6. ELSE: <br> &nbsp;&nbsp; 6.1. Remove patient from queue |
| **Variations**   | None                                                           |
| **Non-Functional Requirements** | **Performance:** Updates to patient history and appointment bookings should be completed within 5 seconds. <br> **Reliability:** The system must be available 99.9% of the time. <br> **Reliability:** Any failure in system operation should be resolved within 30 minutes. <br> **Security:** All patient data, including triage results and medical history, must be encrypted during transmission and storage, complying with relevant healthcare regulations (e.g., HIPAA). <br> **Security:** Access to the system should be role-based, allowing only authorized medical personnel to access and modify patient information. |
| **Issues**       | How does the ED view the virtual ER queue? <br> How does the ED manually place a patient in the ER queue? <br> How would different EDs be connected to this system? <br> How will the triage be performed (video call, phone call)? <br> Is removing the patient from the queue an appropriate response to a missed appointment? <br> How many chances should a patient get to miss their appointment? <br> How long should the nurse wait for a response? |


### View Current Load
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC13 - View Current Load |
| Description    | Patients who feel that they need to visit an ED will be able to use Mister ED to understand the current load of EDs in their area.<br>__Sources: [Project Idea]__|
| Actors         | Patient and Database |
| Assumptions    | <ul><li>The patient is already logged into the system</li><li>The database is successfully updated when the patient has an ED appointment</li><li>The ED location exists</li><li>The ED location supports showing the current load</li></ul> |
| Steps          | <ol><li>Patient clicks the ‘Capacity’ tab</li><li>Patient enters the location of a valid ED</li><li>System calculates and displays estimated wait times for appointments and triages</li></ol> |
| Variations     | N/A |
| Non-Functional | __Performance:__ The system must return an estimated wait time within 500 milliseconds of receiving a request from a patient. <br> __Portability:__ This feature must be available on Android and iOS. <br> __Usability:__ The ‘Capacity’ tab must be visible from the homepage of the website/app. <br> __Availability:__ This feature must be available 99.90% of the year. |
| Issues         | How will the estimated wait time be calculated?<br>What must be done by ER operators to facilitate this feature? |


### Dispatch Ambulance
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC14 - Dispatch Ambulance |
| Description    | EMT responds to the received dispatch request to send an ambulance to the patient in need.<br>__Sources: [Project Idea]__|
| Actors         | EMT as USER |
| Assumptions    | <ul><li>User is logged in</li><li>User has received a dispatch request</li><li>User has dispatch request open</li></ul> |
| Steps          | <ol><li>User selects available ambulance and personnel for dispatch request</li><li>User clicks ‘Dispatch’ button on dispatch request</li><li>Selected EMT team and ambulance departs to address specified in request, and dispatched team and ambulance becomes unavailable for dispatch until they return</li></ol> |
| Variations     | N/A |
| Non-Functional | __Availability:__ Should have less than 6 minutes downtime per year (99.999% availability) since this is a critical medical system. <br> __Usability:__ Ambulance and team selection as well as dispatch button available directly on dispatch request screen, with minimal redirection to allow for fast response. |
| Issues         | N/A |


### Dispatch Request
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC15 – Dispatch Request |
| Description    | The nurse can send a dispatch request to the EMTs for a patient in need.<br>__Sources: [Project Idea]__|
| Actors         | Nurse and EMT (Secondary) |
| Assumptions    | <ul><li>Nurse has a strong internet connection</li><li>Nurse is logged in to system</li><li>An EMT is available to receive the request</li></ul> |
| Steps          | <ol><li>Nurse enters dispatch request window</li><li>Nurse enters location of incident</li><li>Nurse enters additional info about the patient and their situation</li><li>Nurse finalizes dispatch request</li><li>Request confirmation is shown to the Nurse</li><li>The request is sent to EMT team closest to location specified in the request</li></ol> |
| Variations     | N/A |
| Non-Functional | __Performance:__ The request must be sent to EMTs within 3 seconds of confirmation being shown to the nurse. <br> __Reliability:__ The dispatch system must be available 99.99% of the time. <br> __Reliability:__ In case of system failure, the system should automatically retry sending the dispatch request within 5 seconds and log the failure for review by the technical team. <br> __Reliability:__ In the case of system failure, the nurse will be notified to contact the EMT using other avenues. <br> __Security:__ All data related to the dispatch request (location, patient information, etc.) must be encrypted during transmission and storage. Only authorized personnel should have access to this data, and the system must comply with healthcare security regulations (e.g. HIPAA). <br> __Usability:__ The system should ensure that the nurse can complete the dispatch process in under 1 minute with minimal training. <br> __Usability:__ Clear error messages must be displayed if any required fields (e.g., location) are missing, and input validation should be performed before the request is submitted. |
| Issues         | How will the Nurse know what information to include with the request? |


### View Schedule
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC16 - View Schedule |
| Description    | To understand the patient's situation, the doctor must be able to view the schedule of upcoming patients who have been determined to need care through the triage process.<br>__Sources: [Project Idea]__ |
| Actors         | Doctor and Database |
| Assumptions    | <ul><li>Patient is registered</li><li>If the Patient has a medical history or triage results, that information is available in the Database</li></ul> |
| Steps          | <ol><li>Doctor navigates to the page to view the schedule</li><li>Doctor selects a patient from the schedule</li><li>Database fetches patient medical history</li><li>Doctor views the patient's medical history</li><li>Database fetches the patient’s triage results</li><li>Doctor views the triage results</li></ol> |
| Variations     | __4#__ There is no medical history available <br> __6#__ There are no triage results available |
| Non-Functional | __Response Time:__ The system must display the patient schedule and related information (medical history, triage results) within 2 seconds of a request. <br> __Performance:__ The system must be able to handle up to 100 concurrent users accessing the schedule without performance degradation. <br> __Security:__ Only authorized users should be able to access the schedule and view patient medical history or triage results. <br> __Privacy:__ The system must maintain the privacy of patient data, complying with healthcare regulations (e.g. HIPAA). |
| Issues         | Medical history or triage results may not always be available for all patients, which could slow down the decision-making process. |

### Book Appointment
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC17 – Book Appointment |
| Description    | Adds a record of when a patient will visit the ED. <br>__Sources: [Project Idea]__ |
| Actors         | Nurse and Database |
| Assumptions    | <ul><li>Nurse has a strong internet connection</li><li>Nurse is logged in to the system</li></ul> |
| Steps          | <ol><li>Nurse enters ‘Add Appointment’ window</li><li>Nurse enters appointment type</li><li>Nurse enters date of appointment</li><li>Nurse enters actors associated with the appointment (Patient, Nurse, Doctor).</li><li>Nurse enters notes about the appointment in text (e.g. patient symptoms)</li><li>Nurse finalizes appointment</li><li>Appointment confirmation is displayed</li><li>Appointment is added to the database</li></ol> |
| Variations     | __1#__ The ‘Add Appointment’ window may display automatically as a step in another use case, or the Nurse will manually navigate to the window |
| Non-Functional | __Usability:__ The ‘Add Appointment’ window must have an intuitive and user-friendly interface that allows the nurse to complete the process in under 2 minutes with minimal training. <br> __Usability:__ Form inputs should be clearly labeled, and any errors (e.g. missing fields) must be highlighted with clear instructions for correction. <br> __Data Integrity:__ The system must validate all inputs (e.g. appointment type, date, associated actors). No appointment should be added to the schedules unless all required fields are properly filled and validated. <br> __System Integration:__ Once the appointment is finalized, it must be synchronized across all relevant systems (e.g. the actors’ schedules, patient history, and hospital records) within 3 seconds. |
| Issues         | How will scheduling conflicts be checked, if at all? <br> How will the nurses know the format for each of the fields? |


### View support ticket
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC18 - View Support Ticket |
| Description    | The admin can view any tech support tickets created. <br>__Sources: [Project Idea]__ |
| Actors         | Admin |
| Assumptions    | <ul><li>Admin has privileges to view support tickets</li></ul> |
| Steps          | <ol><li>Admin clicks on the system tab to bring up the system view</li><li>Admin views support tickets and their status</li><li>Admin clicks on an individual ticket</li><li>Admin views specific details about the ticket</li></ol> |
| Variations     | N/A |
| Non-Functional | __Security:__ System information must not be displayed to users without correct authorization. |
| Issues         | N/A |


### Close support tickets
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC19 - Close Support Tickets |
| Description    | The admin can flag a particular ticket as closed if they have resolved the issue. <br>__Sources: [Project Idea]__ |
| Actors         | Admin |
| Assumptions    | <ul><li>Admin has privileges to close support tickets</li><li>Admin has selected a particular ticket</li></ul> |
| Steps          | <ol><li>Admin clicks the ‘Resolved’ button in the support ticket</li><li>A message box is displayed</li><li>Admin types out further details about the issue if necessary</li><li>Admin clicks the ‘Submit’ button</li></ol> |
| Variations     | N/A |
| Non-Functional | __Security:__ User information gathered by the system for support functions must be encrypted. |
| Issues         | There could be user statuses other than open and resolved. |


### View Notifications
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC20 - View Notifications <br> __Sources: [Project Idea]__ |
| Description    | <ul><li>Users view any notifications they may have</li></ul> |
| Actors         | Admin, Doctor, Patient, **or** Nurse as USER |
| Assumptions    | User is signed in to their account. |
| Steps          | <ol><li>User clicks on the bell icon.</li><li>User views any pending and previously viewed notifications.</li></ol> |
| Variations     | N/A |
| Non-Functional | __Availability:__ Notifications must be available 99.9% of the time.<br>__Security:__ All notifications should be encrypted during transmission. |
| Issues         | N/A |


### Send Message
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC21 - Send Message |
| Description    | The admin can send a message to other users. <br> __Sources: [Project Idea]__ |
| Actors         | Admin |
| Assumptions    | <ul><li> Admin has privileges to send messages </li></ul>|
| Steps          | <ol><li>Admin clicks on the message icon.</li><li>A message box is displayed.</li><li>Admin types out the message they wish to send.</li><li>Admin selects users to send the message to.</li><li>Admin clicks the ‘Send’ button.</li></ol> |
| Variations     | N/A |
| Non-Functional | __Security:__ Messages must be encrypted. |
| Issues         | N/A |
