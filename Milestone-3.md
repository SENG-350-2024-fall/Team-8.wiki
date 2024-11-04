# TO DO:

## Architecture Tactics - Availability
- Checklist
- List of at least **five** selected tactics
    - Describe how the tactic is manifested in our design
    - Outline how we plan to test whether the quality attribute objective is met
- Implement with code

Chosen tactics:

### Exception handling
- Manifestation in Design:

### Exception detection
- Manifestation in Design:

### Timestamp
- Manifestation in Design:

### Heartbeat
- Manifestation in Design:

### Exception prevention
- Manifestation in Design:


## Design Patterns
- Identify and plan at least **five** design patterns
    - Describe each design pattern in general and how they manifest in our design/system
- Implement with code

### Singleton Class
Ensures a class has only one instance and provides a global access point to it. It is useful for centralized management of resources or configurations.

- Manifestation in System: Database API

### State Machine
Manages an object’s behaviour based on its current state. It allows the object to change behaviour dynamically as its state changes.

- Manifestation in System: Tickets and EMT

### Factory Method
Defines an interface for creating objects but lets sub-classes decide which class to instantiate, promoting flexibility in object creation.

- **Manifestation in System:** This design pattern was used in Account Creation and Login. Since many different types of users would use our system, each with their own sets of responsibilities/functionalities, a factory method was used to create the different types of users. It creates a User object of either Patient, Nurse, Doctor, EMT or Admin.

### Decorator Pattern
Allows behaviour to be added to individual objects dynamically without affecting other objects of the same class, enhancing flexibility and modularity.

- **Manifestation in System:** This design pattern was used in Account Creation and Login. This is used in conjunction with the User Factory Method (explained above). Many user types will have their own sets of permissions to grant access to certain functionality. Therefore, a Decorator Pattern was designed to grant a user many different types of permissions. This provides flexibility since the permissions are not hard-coded with the user type. So if any changes or additions are required to the user types, even if a new user type were to be added, this design pattern will provide a flexible approach to granting permissions.

### Chain of Responsibility
Passes a request along a chain of handlers until one handles it, enabling different parts of a system to handle requests independently and flexibly.

- **Manifestation in System:** This design pattern was used in Account Creation. In particular, this design pattern was used as a validation checker when creating an account. Since an account has many different constraints (certain fields are required to be filled in, passwords must be greater than 8 characters, etc.) it was easy to implement the Chain of Responsibility pattern for **each** constraint. The validation checker is performed prior to adding the user into the database. If a constraint isn't met, the associated validation checker will return an error, which gets displayed to the user so that they know what they need to do for the account creation to succeed.


## Updated UML Diagrams & System Description
- Update all the previous UML diagrams and the system description according to feasibility and changed requirements
    - Include rationale for changes

## Programming Tasks
- Get JSON Server set up for a fake backend **(Jacob)**
    - Include the Single Design Pattern **(Jacob)**
- Factory Method for the account creation **(Simran)**
- Chain of Responsibility for Account Creation Validation **(Simran)**
- Decorator Pattern for Account Creation User Type **(Simran)**
- Profile Page (Information saved in Database)
- Support Ticket (Common View)
    - Add Ticket Endpoint in db and store ticket information
- Support Ticket (Admin View)
    - View list of Tickets in db and be able to Complete
    - Incorporate the State Machine
- Triage Page (Patient)
- Triage Page (Nurse)
- Notification Page (Common View)


## Programming Tasks (Moved to Next Milestone)
- Factory Method for the Triage Requests
    - Create Triage objects
- Decorator Pattern for Triage Results (Dispatch Request, Book Appointment, etc)
- Notification classes setup for all different notification types
- A Profile Page for all users
- A Notification Button showing all notifications
- Different Homepages for each user type
- A Schedule page for Nurses and Doctors, where they see the current day schedule
    - Would need the a database setup for appointment bookings
- Have a queue for the Triage requests
- Have Nurses interact with the Triage Queue
