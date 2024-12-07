# TO DO
- Specify the implementation goals for this milestone
  - Indicate which goals were shifted from previous milestones and why they were shifted
  - Implement them and comment on completion<br><br>
- Summarize the goals from previous sprints?
  - The description seems to imply this but it's not totally clear

## Implementation Goals for Milestone 4
For this milestone, our general objective was to flesh out and complete the main functionalities of the Mister Ed. system:
- Requesting and Performing Triages
- User Support Tickets
- Appointment Booking
- EMT Dispatch

The overall goal was to be able to be able to run through the average experience for each user (a happy-path test, essentially) without encountering any problems (major bugs, missing features, etc.). The specific, programming tasks created for this milestone can be found in our [issues section](https://github.com/SENG-350-2024-fall/Team-8/issues?q=is%3Aissue+label%3A%22Milestone+3%22+).

In previous milestones (milestone 3), we had the goal of implementing all of the desgin patterns (singleton, state machine, factory method, decorator, chain of responsibility) as well as basic backend tools such as databases, queues, and a logging framework to allow our system to store important data. We achieved the goal of implementing all of these systems. However, they were not complete by any means. We had discussed having hospital-specific triage queues, but the time constraints and the cross-class work that would need to be done to implement this required us to reduce our scope from "fully working" to "functional, but expandable" when it came to the triage process. So, most of the location-specific functionality was moved to milestone 4 instead.



In this milestone, we had to change the structure of the nurse and doctor classes to include their hopital. In addition, we needed to implement location-specific functionality to the triage queue. This was the majority of the work done to the framework laid out in milestone 3 to implement a location-specific triage.


