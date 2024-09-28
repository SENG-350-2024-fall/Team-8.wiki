# Use Case View

## Actors
*"Identify the actors using the application."*

## Use Case Diagram
*"Identify and model the use cases in a use case diagram."*

![Admin Use Case Diagram](http://www.plantuml.com/plantuml/png/TP31Rk8m48RlVefHxkn20Yoi409bkMqh1A9tAnw2rSH6dabfLVNTQo9IMwIzVV7_-PzuLiJISLDNei8Z0rjmkZmnAEsmO6sDa0LR1ybQrTea80ca4jTCch92I1uqCJhOg0JU1K13M4Zovxb3oGZheh2DOMfl7l9HhFn3twrVlFPx5r1XXVsBQNpnlosrkGNPNM0RlYNZE7dIU843eOEjiqTTOLSyYQtyv5_rDHksw6fDfAtfx6biRvJcRpl_z2RltuYn1lz_dJEBdHqICZHjbIIwMASwRzxhekPyjew1TV6Ct2rs67jvPGb_44Unk4UZe4OYMM8dfBs9ZvRrKHUIeqsCCY74Xv0A1eFbzJjW6Z0BE0uu2JWLVbtmgps5lx1Ou2kZKRHS1cSMS1uD74QSHfo9wolRJY_TbOgLXwQkFW40)

@startuml
left to right direction
actor "Admin" as ad
rectangle "Mister Ed" {
  usecase "Create Accounts" as UC1
  usecase "Deactivate/Reactivate/delete Accounts" as UC2
  usecase "Login" as UC3
  usecase "Logout" as UC4
  usecase "View User Profiles" as UC5
  usecase "Change Account Permissions" as UC6
  usecase "Edit User Profiles" as UC7
  usecase "View System Logs" as UC8
  usecase "Reset user Passwords" as UC9
  usecase "View support ticket" as UC10
  usecase "Close support ticket" as UC11
  usecase "Send message" as UC12
  usecase "View Notifications" as UC13


}
ad --> UC1
ad --> UC2
ad --> UC3
ad --> UC4
ad --> UC5
ad --> UC6
UC7 .> UC5 : <<extends>>
ad --> UC8
ad --> UC9
ad --> UC10
ad --> UC12
ad --> UC13
UC11 .> UC10 : <<extends>>

@enduml




![Doctor Use Case Diagram](http://www.plantuml.com/plantuml/png/TL1DIyGm4BtdLpnwNt-0B6KFkw2WA2fUIsXdkmFPH9A97uZ_tROfcjXwckHz3FFUBeZs4iz66JeAnC5pVn9qxAaLTbOfGBVYFAgz6sS57T1DJwL6aRQz8LIt78Gy3liAdmg8WLeT1loPwGtttXtPqEHz7O3c9G6vyD2n548QW3NXZUjnRIU9SNt3zYzv5-M7TL4MrpnvrZtXWK8q4dwFaWblVC8NjiVsH5tCKuGPMURLmcG5Lnp4-OyiToAQKoAK-b8gbOdDfYwxoJ-ug8i-Bh7TqhkGxK9TvnlcHj8ONNC9_nhA8CLliAzUNUvQjvHTbexTCEFPV0C0)

![Nurse Use Case Diagram](http://www.plantuml.com/plantuml/png/RPFVRzCm4CVVyrUS-XwqZAri2A6LhX983A9ry6xPHsOjiODz5aoe_piNMyqFjr8UyitdupldBDzv4ev2rnP5B-IBQ11gfplXNk5V0I0aMGUhRy5vN87mO8QtuZ3PUvJMgCpVg4uRxSa9Zd6T6BvCGYr8ew68-lG-mTt3KmJOqT39eIHXcXPXzS0rqS7kFl8E5JVbTS6Z59xvrXhY8h0FVMzTAlzZMmtEhCf6IXjCeaBAkF5PaKTiOfl8DrjUl-G_DVxX8TbVkiNHkLmwEwNfn7cxTEwnHS8JwsffVRKDV0yqukjJ_CMCT7rkgsc-y5bxikvrTD-TSVVo6LMOxUQ6fKC-FnwkDjJXSOPzdy_moMdHOAfISvNipxNl1SbdUCJV0JsDtktI-sJj2sJTebTTiBWyTnKaGTQsgjBk-KaHFhn9-u7te8riWqAVq4L2KShOxNbKn6DdbiwM4VubDCelmLK6raTmFGD5l5PGbX-1sqmfYdc-pF8wopSfnrZFOphqSHHbELuz_X1pkgNffpd76rZS8G-tQ_y3)

![Patient Use Case Diagram](https://www.plantuml.com/plantuml/png/TP9TJp8n48Nl-oictFE6vJjlYC40YIQeHCNxfZkiZRljsawZHFdlTZyMs2eNRPevJq_FJ3gtn0svB6KfxWX8Wv79Aq4i3GgIMZ6MS_764uIDaHatU_XY05oGDj3PS9Aeg0FSGbwTJ-BMeYaLvm_im5ZXo5MI8dJkf2Kqi5gMG8QnTsK0PyIr4DhLrbo8ybKeh0ItNdx4fBGezUqYQgil4ZzyNhsJATP4lqsiOaa1CMWJIqoHC626RMQj4tXmL8kZt-AjghNn7m7hwS6DjAJDlccbI7e8fv7dMYhAi9b8deSJUJQI9qtEIJYjTuUMeCL4GSFtckHktwHge5wP1e2TaGkjY0k29-TZcICQiR33XJEcw72jULnJq-8dv7Ndi-zkzJlyRPZzyt8V_eDK8dKnsYFMxLuL4lEheWQUmaz25TjJSNWg1ZV7pAyA6bs4edvGc8R0W1LRvJEvd3EAmaAFpVs3Baj_0000)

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

### Register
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

### Log In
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

### Triage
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

### View Current Load
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC05 - View current ED load|
| Description    | People who feel that they need to visit an ED will be able to use the "Mister ED" system to understand the current load of EDs in their area. <br>__Sources__ [Project Idea]|
| Actors         | Patient (Primary)<br>ED Database (Secondary)|
| Assumptions    | The database is successfully updated when a patient has an ED appointment<br>The ED location supports showing the current load|
| Steps          | <ol><li>The patient clicks the “Capacity” tab on the “Mister ED” interface</li><li>The patient enters the location of a valid ED into “Mister ED”</li><li>The database sends capacity information to “Mister ED” </li><li>“Mister ED” displays the current load as an estimated wait time.</li></ol> |
| Variations     | __#1.__ “Mister ED” may be accessed as a website or a mobile phone application|
| Non-Functional | __Performance:__ the system must return an estimated wait time within 500 milliseconds of receiving a request from a patient<br>__Portability:__ this feature must be available on Android and iOS.<br>__Usability:__ the “capacity” page must be visible from the homepage of the website/app.<br>__Availability:__ the check availability feature must be available 99.90% of the year|
| Issues         | How will the estimated wait time be calculated?<br>How often is the estimated time updated?|

### Notify Patient
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC06 - Notify Patient|
| Description    | Patients who can safely be triaged virtually but still need to visit the ED can wait from the comfort of their home and will be notified to come in when it is time to see them by the "Mister ED" system. Patients who need to be triaged in person are asked to attend but can then return to their homes until it is time to see them.<br>__Sources__ [Project Idea]|
| Actors         | Patient (Primary)<br>ED Database (Secondary)|
| Assumptions    | The patient has created a “Mister ED” account.<br>The patient is signed into their “Mister ED” account.<br>The patient has completed their triage.|
| Steps          | <ol><li>The Database sends the appointment info to the application</li><li>IF the notification time is passed __and__ a notification for that notification time has not been sent<ol><li>the application notifies the patient of their appointment</li></ol></li></ol> |
| Variations     | N/A|
| Non-Functional | __Portability:__ This feature must be available on Android and iOS.<br>__Configurability:__ The system must be able to handle sending more than one notification (i.e. the number of notifications must be configurable)<br>__Configurability:__ The notification times must be configurable from 24 hours before to 10 minutes before an appointment.<br>__Configurability:__ The type of notification must be configurable (e.g. as a push notification or alert on mobile devices)<br>__Performance:__ The database must be polled at least once every minute|
| Issues         | How will patients be alerted for missed appointments?|

### Contact Nurse Hotline
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC-06 - Contact Nurse Hotline|
| Description    | After undergoing a virtual triage, the patient may be suggested to follow a course of action, such as contacting the nurse/clinician hotline over the phone or internet, instead of visiting the ER.<br>__Sources:__ [Project Idea] |
| Actors         | Patient (Primary)<br>Nurse/Clinician (Secondary)|
| Assumptions    | <ol><li>Patient is registered</li><li>Patient has been triaged</li></ol>|
| Steps          | <ol><li>Patient is signed in as a registered user</li><li>Patient clicks the “Contact” button</li><li>System displays phone number and a method for contact over the internet (chat system?)</li><li>Patient dials the phone number</li><li>Nurse/clinician answers the phone</li></ol>|
| Variations     | __4#__ Patient initiates a chat<br>__5#__ Nurse/clinician receives chat notification|
| Non-Functional | __Security:__ The system must encrypt communication through phone and chat interactions<br>__Availability:__ The chat system must be available 99.9% of the time<br>__Performance:__ The system must handle up to 100 simultaneous chat sessions without performance degradation<br>__Usability:__ The user interface must be intuitive, allowing patients to contact the nurse/clinician within 3 clicks<br>__Privacy:__ The system must maintain the privacy of patient data, complying with healthcare regulations (PIPA, FIPPA, etc.)|
| Issues         | Is a chat system the best method to use for the contact option over the internet?<br>What happens when there is no nurse/clinician available to answer the phone or chat message? Do we need a fallback system, such as automated messages or a queue?<br>What measures will be in place if the patient loses connection during a phone call or chat session?|

### Patient History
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

### View Schedule
| Title          | Content        |
|----------------|----------------|
| Use Case       | UC22 - View Schedule|
| Description    | The doctor must be able to view the schedule of upcoming patients who have been determined to need immediate care through the triage process, in order to understand the situation of the patient. |
| Actors         | Doctor (Primary)<br> Database (Secondary)<br> System (Secondary)|
| Assumptions    | <ol><li>The patient is registered</li><li>If the patient has a medical history or triage results, that information is available in the database</li></ol>|
| Steps          | <ol><li>The doctor navigates to the page to view the schedule</li><li>The doctor selects a patient from the schedule</li><li>The system checks if the patient has a medical history</li><li>The system displays the medical history</li><li>The system checks if the patient has triage results</li><li>The system displays the triage results</li></ol>|
| Variations     | __4#__ The system informs the doctor that no medical history is available<br>__6#__ The system informs the doctor that no triage results are available|
| Non-Functional | __Response Time:__ The system must display the patient schedule and related information (medical history, triage results) within 2 seconds of a request<br>__Performance:__ The system must be able to handle up to 100 concurrent users accessing the schedule without performance degradation<br>__Security:__ Only authorized users should be able to access the schedule and view patient medical history or triage results<br>__Privacy:__ The system must maintain the privacy of patient data, complying with healthcare regulations (PIPA, FIPPA, etc.)|
| Issues         | Medical history or triage results may not always be available for all patients, which will slow down the decision-making process|