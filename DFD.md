# DFD Level 0

![DFD-0](https://github.com/user-attachments/assets/5b068281-806c-44bb-b8e7-5044ef0379d4)

This is a level-0 Data Flow Diagram. It consists of all the main processes in the MisterED system and the main data that flows between them and the entities. Each process is numbered so that for level-1 DFDs, all sub-processes are categorized with their main process. Below are small descriptions for each process:
- **Capacity:** The wait time for triage and physical capacity of a requested ER.
- **Triage:** The triage process using the MisterED system.
- **User Management:** All user specific tasks, such as viewing past assessments, creating/viewing account, and editing/deleting account.
- **Dispatch:** The dispatch process if a patient needs emergency attention.
- **Support Ticket:** Users creating support tickets for admins to respond to.
- **Notifications:** Notifications for all user types, such as reminders of upcoming appointments.
- **Schedule:** Patients getting booked for ER visits.
- **System Logs:** System related logging for admins to view.

# DFD Level 1

## 1. Capacity

![DFD-1(Capacity)](https://github.com/user-attachments/assets/5d16ad5f-6728-4f26-adc8-99e549877f52)

This level-1 DFD is showing the data movement when a patient requests the capacity and wait time for a specific ER. For the _Calculate Wait Time_ sub-process, this process is where the system looks at the current queue of patients requesting a triage, and then outputs an estimated wait time.

## 2. Triage

![DFD-1(Triage)](https://github.com/user-attachments/assets/ced29c69-9df5-4ab7-9d04-6e9389648134)

This level-1 DFD is showing the data movement when a patient requests a triage, and the following paths that could be taken. 

## 3. User Management

![DFD-1(User Management)](https://github.com/user-attachments/assets/ded88026-6162-4b81-bfe7-39fc6a032ea7)

This level-1 DFD is showing the data movement of user specific tasks. For clarity purposes, many of the entities have been duplicated for the each process.

## 4. Dispatch

![DFD-1(Dispatch)](https://github.com/user-attachments/assets/37d91c4a-4a83-4567-957e-8c9f05242168)

This level-1 DFD is showing the data movement when a dispatch request has been received. 

## 5. Support Ticket

![DFD-1(Support Ticket)](https://github.com/user-attachments/assets/30f645ef-a564-44c0-a375-295beeca1fcd)

This level-1 DFD is showing the data movement of when a user creates a support ticket for an admin.

## 6. Notifications

![DFD-1(Notifications)](https://github.com/user-attachments/assets/4dae3d0a-7114-4a7b-b493-47ccc3831edb)

This level-1 DFD is showing the data movement for the different types of notifications for the system. For the _Notify_ sub-process, this process searches for new notifications and then distributes them to the associated user.

## 7. Schedule

![DFD-1(Schedule)](https://github.com/user-attachments/assets/928992b9-a2aa-4836-8a8f-c781aef8c827)

This level-1 DFD is showing the data movement of nurses and doctors viewing the schedule of the day for the ER. 

## 8. System Logs

![DFD-1(System Logs)](https://github.com/user-attachments/assets/4b4d9878-50eb-484f-b955-9a2b63e02f65)

This level-1 DFD is showing the data movement of when a system log gets created. The sub-processes that create the log are coded within the system so that they are automatically generated for Admin viewing.

