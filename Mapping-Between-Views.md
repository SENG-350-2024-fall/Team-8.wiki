# Mapping Between Views

## Mapping Between Package View and Component View

Package View provides a high-level logical organization of the system, dividing it into the Front End Package, Back End Package, and Data Layer Package. These packages align with specific subsystems and components in the Component View:

- Front End Package elements such as Pages and Components map to the Homepage Subsystem and User GUI component in the Component View
- Back End Package (JSON Server) maps to backend subsystems including Support System, Account System, Appointment Service, Triage Service, Dispatch Service in the Component View
- Data Layer Package elements such as Users, Notifications, and Queue appear as the components Accounts, Dispatch Request, and Triage Queue in the Component View

| Package View   | Component View                      |
|----------------|-------------------------------------|
| Pages          | User GUI                           |
| States         | User Session                       |
| JSON Server    | Appointment Service, Account System|
| Notification   | Dispatch Service                   |
| Queue          | TriageQueue                        |


## Mapping Between component View and Deployment View

The Component View outlines the building blocks of the system, while the Deployment View shows where and how these components are deployed. The relationship between the two views ensures that the logical structure of the system aligns with its physical implementation

| component View   | Deployment view                    |
|----------------|-------------------------------------|
| User           | User device                         |
| Triage service | Triage system                       |
| Authentication | Auth service                        |
| Dispatch service| Notification system                |
| Appointment service | booking system                 |
| User GUI       | Web Application                     |
| Support System | Support System                      |

