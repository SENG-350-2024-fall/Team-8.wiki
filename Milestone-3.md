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

- Manifestation in System: Account Creation

### Decorator Pattern
Allows behaviour to be added to individual objects dynamically without affecting other objects of the same class, enhancing flexibility and modularity.

- Manifestation in System: Account Creation

### Chain of Responsibility
Passes a request along a chain of handlers until one handles it, enabling different parts of a system to handle requests independently and flexibly.

- Manifestation in System: Account Creation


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
