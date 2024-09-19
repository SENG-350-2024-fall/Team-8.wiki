# Use Case View

## Actors
*"Identify the actors using the application."*

## Use Case Diagram
*"Identify and model the use cases in a use case diagram."*

![User Use Case Diagram](https://www.plantuml.com/plantuml/png/RP31JiCm38RlUGghzw6niar320tA1Gd4QToZr2qHQJmbZW0Xtfr4bE82bwh-ly-Mutra7JWDJZdi69WWsFw9eRK13LloIXkc0DKXOgX0HqZvHnMeVUyGgYjZA7cku5r1WKR7d3O1DIDCC3SUcbDfF5fy-UPmwpiQfPMKRj3Xdp5dqhYdrdPlSi1QuZlgCnl9xZTvIDDgI_MXPiyw7ibw7j1pb6-RDXTyd55BwPheMKgZiv5Eexr1zu-rBSkKGyDYSLcsayLA5hKiThEUfQmsAZV2nKav7vm3lZBwDlw4wrbOVuLR4UxpDmtk4m00)

![Patient Use Case Diagram](https://www.plantuml.com/plantuml/png/LP11IyGm48NlyoiUlKVGnOiiihfwK_7WUW_jR1ti9cKoHKJzxwPnhV4MtlVDp2ERP5vjEWmqyDvW4IhzYw4JvTOa1lAjHKNpw4quM0EVCFwyVz4kiPPyoW-YUT27Vc0qzvAC5RSt3Ju8CszzolcJYk-vpEosfpLvY2RxTrJNid5M6y_2RzXEgfdZBlhkAArgwJh6LroDOvHWXxz5v_H5T6oFzQShZPV0kSjIPn6SAyV_ynLb1-kJUHqk8A4TfeuJRJXq-H-_0G00)

![Medical Staff Use Case Diagram](https://www.plantuml.com/plantuml/png/PO_DIWCn4CVlUOfXxolOreiKgHyUF1G4hVUGdQo3sQHa9gYexswoMI75Gs3-7xyXisFHKTBab4Ch804YZQy20qKqGi4hRIH4wFOuaD4EdaHRsu5cu3BznGV6EBif3qeLMFlHOGQ91IFSttNmfQ3aHdFsdoFf4MVcS7lU9ZSXlC7ryHZ8ouHUbivA_PmiVjH29JrT-qButiAyqEl_9MD2yW8FteQbj6bB-p2G_MpZY_A3-MpOVlVrr2hx_gfSKLKLwrPiL7wmFIjBu1BmGz0Fh39IpLKsoHkN1cIrorcQt2y0)

![Administrator Use Case Diagram](https://www.plantuml.com/plantuml/png/RP31JiCm44Jl_efLxa6YeQs4AjGIBXnwGkM-SjR5mh4hUoD0mB_Zf8dOg3qbC_Ey6iqsCKRkMgSS6GOE4EtnZQ6naJJRu1Lg3X6ANTDQRnD7pB80J82zCyLxQgn61o-CnWnnwlzKVmNzqH4KXqGHTbg7pdCgu5i1T8aqffpLaP1fIeVtX_fM4g-MFgOSdhq98xIGq1CvkZXp9ubzQApvaWUMwbTTrZoTWlNSagmgYuXyl5D9w364TmcDp4eoDNfDxWgrpes6SM7pKvvt77LPFWoxIBMOgMgcLYhdiBdfLu1xe4yctwH_SpapgxEv5gRQva_NkZy0)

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