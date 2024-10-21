# State Machine Diagrams

## Account Management
This state machine diagram illustrates the transitions between states that are shared by the patient, nurse, doctor, and EMTs. The user is initially logged out and, upon logging in, is immediately redirected to the homepage of the system. From there, the user can perform various tasks while having the option to return to the homepage at any time. The user can log out from the homepage.
![Account Management](http://www.plantuml.com/plantuml/png/bOz1ImGn38Nl_HKv2_i7vY3BBe85KL7n8XvAcod1DXcwAVvzsMMiKqP6lAKlxxslsP_K5QqvcRUhTzZjhk5EOiJmKDMqQQ5RXk4yWcLpAnad5x6FpVkV0iiNGtCFy8I12dg55scowUjU2J-9usEHaH8ES4paFs1-WlN2fhUi6LeBTuHV0ZU1T26jE3nAoKv9sFJMJTp6GVUYD9A_L9uQxu0fTKVrjl-oZiBg_FctptMQf6W3pHlurWzLLTYi0tyZzyYXvlG5)

## Nurse
This is the state diagram for the nurse when performing a triage.
![Nurse Triage](http://www.plantuml.com/plantuml/png/RP31JiCm343l-GgVaVO3FQ31DYHkq-26E4I9jrcaJebjQVmzRfcWJBr4xTFpSvIrQ6ngVGblT--mMjt3SouOncFwUsqKJyIdVLH2rWuE-6aeAi1uKHX-C123OyDmuq-D7IisPmSKAoeTF16Jd54WkynLICADCyrTLpdTalYcT8OEzdyRDusKKYomgPpzi_9Yvh7M3qSFmr29jVVXMOOHiy3Hcfwn0LvYJnp754I5tNOnE3rE1oyeCegfSYgMKSB2XMV-Bxjg7c0_B2KF7QsKhx1mrLbWZaSJy__fDNAsldm3)

## Patient
This is a state diagram for the Patient when requesting a triage. From the homepage, the patient selects the 'Request Triage' button which triggers the flow of events being showcased in diagram. Depending on the state of the patient, the triage can result in booking an appointment for a triage visit, or a dispatch request being sent out for the more extreme cases. Once the triage is over, the patient can review their assessment.

![Patient](http://www.plantuml.com/plantuml/png/XPA_JWCn38TtFuLdfBu00-eV6BgWKX0CY25AVAr5cXonKyJRat0S3ReYbfFoo_UTxIHpKPCq7pm0F5-yuEmAryuJr0_EocfBRvb4EUmU4fiTuUKOuH30XAZQnXjRadMuovIhj70EDqQPWY87_8hXDtLUV3AisCKqbfiwmqx92dsRan0AUR8gOq7u0OQ9B1CVot9BahtAITkRH89fY64AphwFfnZZB4B5q3rn-iTRnlXQeaNVHmvwA6xpbq3a13NYaOKLRxOmnTlgRRoC1IM7zzbQ4kcoznz_z73DqXkr--6ickjO9LQsnkCg1iVACK33dfixHEMEoM7iS4HFh-QHwRrsBq8YjKjfr6FP5EoDA3O0m9o2go_n4m00)

## Doctor 
This state machine diagram shows the transitions and states that are unique to the doctor. From the homepage of the system, the doctor can navigate to the patient schedule. From there, the doctor can proceed to select a patient from the schedule to view their medical history. The doctor can return to the homepage at any time.
![Doctor](http://www.plantuml.com/plantuml/png/SoWkIImgAStDuUAArefLqDMrK_38pqqjI4nFvO8nmA9XcQdbcNdfmSaPgIcbEQaALWhEEPd9sGfm0QVIafByF2vKTIXw0n9BCbFpIZmoYqloYog19WIdvgGcboX0nJ6r8Xm3iYyejQIqA4yX91yi601o8NQ32UlZSaZDIm5w6W00)

## Admin
This is a state diagram for the Admin performing their main duties.

![Admin](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuOhMYbNGrRLJyCZFJGr8J4_bWZ70eex9oVcbUIM-YNb0aTpKl18k316mEjUKp1Ae31SI6xiP2ZWCWTcCR08UjuLbffO7bnOKv1ULX6GcPwUMSA6BeEfMGDLU1bIScPUUavzUp8N4ngV5DxMu6CXsAKfCA-52ug2vqY4rBmKOj000)

## EMT
This is a state machine diagram for the EMT and their main states related to dispatch requests and dispatching ambulance.
![EMT](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuOhMYbNGrRLJyCZFJGr8J4_bWZ70eYwPnGM99SaPGQc5fQd59GfM2lu5gNbSQC8e1W3LEEVa5wTYLGGJSynDAir9p4i6gGxBJ2tdmf10DpCeDIMpA3Mv19knO2C24aioK_DAF3ABI_ABAi6ko4pEviAKmkuGGXemGy8f4QWQ21nIyrA08Ga0)

## System Diagram (Patient View)
This is a state diagram of the system from the patient view. As shown in the diagram, all the major functionality pertaining to the patient is represented. 

![StateDiagram(Patient)](https://github.com/user-attachments/assets/e1b04575-32b8-42e9-9d94-c26bff0defe5)