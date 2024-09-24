# Use Case View

## Actors
*"Identify the actors using the application."*

## Use Case Diagram
*"Identify and model the use cases in a use case diagram."*

![Admin Use Case Diagram](http://www.plantuml.com/plantuml/png/RP9DQm8n48Rl-HN3tctnMtieYlLGQ444Um_9k0xi9f2Pr4FfVszSt2Qj7W9FU9_v26J5eeF4jb4D7WN4Gw3w960fe17oJcaZFa2rjYsv2ZI3jkgIQLSt2DKxiM20hQtWIm54HgCPeTe4r8AmDiP79znL7ZR3Kdb1dKPy9krnt-DDnQYiUFCrkMim_XVuADTaKYOVX6SuC0RO1N-a1ll6qp_Rdj9pVcV33aDBpEHTRyzAUsj9xlQStqnEY_NXeWpto2WGknwQ-Uo3xRsb-bRQmc3md2x3ZAECuuoJZDECiunpbGuyT08ymQipJRJ8MLXaN2grGcSlt-47)

admin code
@startuml
left to right direction
actor "Admin" as ad
rectangle "Mister Ed" {
  usecase "Create Accounts" as UC1
  usecase "Deactivate/Reactivate Accounts" as UC2
  usecase "Login" as UC3
  usecase "Logout" as UC4
  usecase "View User Profiles" as UC5
  usecase "Change Account Permissions" as UC6
  usecase "Edit User Profiles" as UC7
  usecase "View Logs" as UC8
  usecase "Reset user Passwords" as UC9
}
ad --> UC1
ad --> UC2
ad --> UC3
ad --> UC4
ad --> UC5
ad --> UC6
ad --> UC7
UC7 .> UC5 : Includes
ad --> UC8
ad --> UC9

@enduml




![Doctor Use Case Diagram](http://www.plantuml.com/plantuml/png/ZP5HIyCm58NVyoikVPy_G4RPS0E5YIBYQmdDNNSbIyRDpNI8_zsieQwr7VYKzfppXPDx5q4qIznRPN4h81wOcfs08SPQo3kb07Gjdg5O-VDPW0vWsa-bpY7j6ejGF58GP5Yl2lXAJ0nOwv3qDy8FU6Q_9OijUqn2TSX2FxWs98CW9c4gkF4DFBWsOdrJaVjhFaNvTNsKKPjN9jqWl628LiAbbBHwnLdlOqlp7aDgfuNGfPF9CycfHNNhLOVifSBP6-27z8mZmjBiAGJoBeDPhNIdZehUHMPq0XklpQLcdTNA9dM4T1NlAOZdquNg-ksoeTItKdcDC9kLmwtqV-2c76pY5kPp_1Hq9fHbxuPk5_b8L3V-Qy3ap2UqTDMr6G-ldcR7O_uFDJcpgoyPhsMHGd5lVm00)

![User Use Case Diagram](https://www.plantuml.com/plantuml/png/RP11JyCm38Nl-HLMxqDZOvk641fi5oGGI6ZSlTGhqT9aIbp1XFZl9AmKTt2fQh_FByzUHCR0JMsLfIq3UmYcUcKeJI3DnZkbzgXtM14y1LDZEC270a3DFa2nZXGAm0XD-b6V7VfCshlo15uXumOZVG-KcuJd9z1Lbg2uqTetZeiyaDrq0g5O1a8cwCGqk5wUI-B5qDkF3dTkwrje9A4LMVfZSo691r-QxK4QJAHyxwkajShyL7bikcZ3j5LlhVtU6ySrEOvojowvq5kFiOHklTz9g6MclIEXqsJ_eMOvJC8230RNEPqiHh8OosBUcndAQghQ6wOQoWqecV_OKyaQhixoWU4Iw9t9bV6tEUarnyVcJ3GNwTlKzWi0)

![Patient Use Case Diagram](https://www.plantuml.com/plantuml/png/TPDHJzim4CVV_IbEl7SYj52OqCH6cPZ4DaG7xrVxabeuSMHVjA6Dxpx7IKZYhG-MxFl_xf_pdNFb6HqtfH66SWQsu7InPr3QaMHjAo5gbCzO4DmxNQ9xWTy202LR1qVto9egFWBqK7VxKNpqvABIX8ru7Oss96sb4gklfBH40rl6F8zfljsDm0OPT-WfQchN6hObObKO2kdQCpcusKIv91MyG-w4-2YbRVfQKShuRMXha-Y3_415i73OtZaoZzVPd7ZIz3CqmURQK4-Sp8aRfJaXbdDYGuQO4cOrP-vi0TyRxiNJVyKlGu5dS-sMqF0URhLdwrw6IxGrlgQzg6khAovfw4TTf_tuuJGMGuNhkVR9scT8F09ryJy7U23Vc079advivPvKOoWC3fwqrszSqfDlbdMkvMmwn_5Y06B2VIPIk_3C1YOJwG2l6-UeOhYpg7hgF3xExld2vPz5zs13Dbo-QuSCxq5NqZIA_1ksM7o8ym-hevQ1ebzCbV9ZS3K6aymp4LO7dHw4ifCaS1woBhgizU6grYAiZigMKooUk_ZgS7gMfO5Z8KfIuGHgrvk4VVT_Hg_fSJqvNL6bcjBy1G00)

![Medical Staff Use Case Diagram](https://www.plantuml.com/plantuml/png/TP3FJiCm38VlUGghzt8Pt10QWWk7IPEcSVSIfqIaJfMuGXFitScV2ieaRlQlNpyxtYR1AFFebISh806Y6zu4Z8kanGLM4-ft70ZsqOqOp_2f051BYD3jo3YD7Ww2rdQ02LAfVe5ZebZpEHVgykCwa0vihcpFA7Z2HFK7SyguAZiW3vwWswCuOe52LM9QWc9OSOzQXvcbgpcKmHfJpbyTVS3o4LxOXYevFjt-nNR1E7jU0tSPk5pDcARWM4PYIVyCMXFDiwcUygfw9BZ_wjjPMjlt3sMRrhLce_9qk6dvidhcoctM_YLIMs8pZ_uR)

![Administrator Use Case Diagram](https://www.plantuml.com/plantuml/png/RP51Qm8n48Nl-HN3tYrKgqAHejLB3u8WxNrCPcqmcqWoIokj_xtPx5etjfTbtykNbyVCF31whYiZ39KCxC3h_Jk3qfuaQsV54UK1zmGRholq9_WI02ZPUIWMgj9M1_OOPG4O01ld2gn9QOa6jenbcO3G_8dpR-gMfBFg9dU5Z3iCb6weNSIRCcZtXg3O86ko36WLPFdGN2jIJWzVIEbgow4z0AW3oHWDnT8JCa5tdfvwNTxdp9kcZmi1BxPq7JRCiHKP-XFra3DhftHvweUC8t0MDssFHwSjLvGrpjfaH0eQvTYpSuS-rb6Jd5gYbMJ-uQQfrbcaLSBiUz3jhDM3mLCQKryDCpNAr4HS5X2DPfVz_fqL4s1srumC7e4-cQmALtEScQFMdFRCUVpMbVa1)

![Databse Use Case Diagram](https://www.plantuml.com/plantuml/png/NO_12i8m38RlVOgVtdlmBZ9m7fM1-01PcytYreusEmpntQqJXdW89E7x4lug2oMPnq4Dt0aa8ld-Bd0-iHKVWvh8FgXdDCcFb1Oy5K1MOeAkIQYbp1gKuLhrsk0hsnZS7zwGU0woqjEtByhd3uL-OEYppy89frglsfpPKYxxInJVBVZrRyTTSPLhOSnXdKfXRynsMLKSN0ds1W00)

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