---
NOTE: This is a template from [Software Architecture Documentation Template](https://wiki.sei.cmu.edu/confluence/display/SAD/Views) for the content that should be included in every type of view (not just for module views).

---

# Component View

## Primary Presentation

- Is usually graphical
- Should include a key that explains the notation
- Shows elements and relations among them
- Shows the information you want to convey about the view first
- Should identify elements that are external to scope of the view
- If external entities are not clearly marked in the diagram, consider adding a context diagram

![ComponentDiagram](https://github.com/user-attachments/assets/4607834b-2d19-4018-89f3-f148abd762f5)

## Element Catalog

#### Homepage Subsystem
The Homepage subsystem showcases the process of a user logging into the system and the different services that they have access to. Each user role (Patient, Nurse, Doctor, EMT, Admin) will have their own homepage where only select services required for their role will be available to them.

| Element Name | Description |
|------------|-----------|
| User | A required interface that represents different users (Patient, Nurse, Doctor, EMT, Admin) accessing the system. |
| Authentication | A component that represents the authorization process when a user attempts to log into the system.  |
| User Session | A required interface that represents the user session that gets established after a user is authorized. |
| User GUI | A component that represents the Homepage View which a unique for each type of user (Patient, Nurse, Doctor, EMT, Admin). |

#### Triage Service Subsystem
The Triage Service subsystem showcases the process of a patient joining the triage queue, waiting for their triage form to get reviewed by the nurse. Depending on the results of the triage, system will either use the Appointment Service or the Dispatch Service.

| Element Name | Description |
|------------|-----------|
| Patient | A required interface that represents the patient requesting an online triage. |
| Triage Queue | A component that represents the real-time queue in which patients have to wait for their turn for a triage.  |
| Triage Form | A required interface that represents the triage form that a patient needs to fill out for nurses to assess. |
| Triage System | A component that represents the process in which nurses access triage forms and determine the triage results. |

#### Appointment Service Subsystem
The Appointment Service subsystem showcases the process of a nurse booking an appointment for the patient to come in-person to the hospital.

| Element Name | Description |
|------------|-----------|
| Triage Results | A required interface that represents the patient's results of their triage. |
| Appointment | A component that represents the appointment process in which a nurse determines when a patient can come in to the hospital.  |

#### Dispatch Service Subsystem
The Dispatch Service subsystem showcases the process of an emergency occurring where a nurse determines that the patient needs an ambulance and the EMT is notified and dispatched to the patients location.

| Element Name | Description |
|------------|-----------|
| Triage Results | A required interface that represents the patient's results of their triage. |
| Dispatch Request | A component that represents the process of an EMT receiving a dispatch request and then dispatching to the patient's location.  |
| EMT | A required interface that represents the EMT accessing dispatch requests. |

#### Assessment Service Subsystem
The Assessment Service subsystem showcases the process of viewing/adding/updating patient assessments into the system. This service allows for users to view assessments, with patients only viewing their own assessments while nurses and doctors can view all patient assessments.

| Element Name | Description |
|------------|-----------|
| Triage Results | A required interface that represents the patient's results of their triage. |
| Patient Assessment | A required interface that represents a patient assessment saved in the system. |
| Assessment System | A component that represents the process of traversing/viewing the patient assessments in the system.  |
| Assessment Search | A required interface that represents a user searching for assessments. |
| Search Engine | A component that represents the system process of searching through patient assessments. |
| Search Assessments | A required interface that represents the search results of the patient assessments. |

#### Support System Subsystem
The Support System subsystem showcases the process of creating/viewing tickets of issues that users have. Users (Patient, Nurse, Doctor, EMT) can create tickets while admins can view and complete tickets.

| Element Name | Description |
|------------|-----------|
| Create Ticket | A required interface that represents the create ticket form that the user fills out. |
| Ticket Queue | A component that represents the process of a ticket getting added into the database.  |
| Ticket | A required interface that represents a ticket being retrieved from the database. |
| Tickets | A component that represents the process of viewing tickets sent in by users. |
| Ticket Search | A required interface that represents an admin searching through tickets. |
| Search Engine | A component that represents the system process of searching through tickets. |
| Search Tickets | A required interface that represents the search results of the tickets. |

#### Account System Subsystem
The Account System subsystem showcases the process of creating accounts and getting stored in the system database.

| Element Name | Description |
|------------|-----------|
| Manage Account | A required interface that represents the system requesting accounts stored in the database. |
| Accounts | A component that represents the process of retrieving/adding accounts in the system database.  |
| Account | A required interface that represents a user account. |
| Create Account | A component that represents the process of creating a user account. |


## Variability Guide

- Points where system can be parameterized or reconfigured. Examples:
  - Number of instances in a pool
  - Support for plug-ins or add-ons
  - Support for different versions of OS, database server or runtime environment
- Maybe the view is a reference architecture
  - Provide guidelines to instantiate it

## Other Information

- Description and rationale for important design decisions (including relevant rejected alternatives)
- Results of analysis, prototypes and experiments
- Context diagram

## Related Views

- Relation (Parent, Refinement, Common elements, etc). Name of view and a link to it.