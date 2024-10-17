![Activity Diagram](https://www.plantuml.com/plantuml/png/LOxFQiCm3CRlVehlcBv2SrZ7o6s3qUooet6KLE38p98BUVivBkdOHGZz-Ns_YvhFLjReMkFExsbXwHtFw5eBBI6GwbpYombs8q7tJNfo0CvN-Yca1ili5-hRB2IPIZXcyEBZfgnjYHtxwOr9348qAIpXpig6uVhaIsfuF292I2l9XDTebAK-tmbZYiKuIN_STLjr0aMbFU8jit7m4SDAUI49sy5kTq_uk7E7ZoyzE8tmNs0CDvfAf2huCErT_UBvhxfBBMMDlm00)



@startuml
start
:Login;
if (Login successful?) then (Yes)
   :Request triage;
   :conduct triage analysis;
    if (Patient needs to visit ER?) then (no)
       :Reccomend Alternative Solution;
       (yes) elseif (Critical Emergency?) then (yes)
       :Send EMTs;
       else (no)
       :Schedule ER visit;
endif
endif
end
@enduml


![StateDiagram(Patient)](https://github.com/user-attachments/assets/e1b04575-32b8-42e9-9d94-c26bff0defe5)

(This is my patient state diagram. If we want to use this as reference for the actual activity diagram - Simran)

## Swimlane Activity Diagram
This is the Swimlane diagram for the main triage activity
![Swimlane Activity Diagram](https://www.plantuml.com/plantuml/png/PP3DRW8n38JlUGfBlS0hi1UgbcChH7c1a9XTgub3OmTffJnypGySskFEpdpZoLhKLsqvkRxrIiZQtLLognt-D1I5VIK_uk1M6rQizq-mVyt4_f9ed7IiVkwVhGhsIp2NCyBfneDZBVbXNxqLZYteW-BPfrb81aT7M6pl2KQC0bhWJ48AczqII631PGaw8LyQGYWPEO9FYfKjPuLQqQkfEZZHSdAO164neoolTC5AfGbaZ1Hy0inOH-Gm_wL_XGbZIsZ5jmkUCm-fONylGKkrdQyn4vCerkVMu2l-Rt--Z0zsg5SZV-m7XnpfQEWJyNStnGoHn51X0fyFBNaE3zhQp2sdNm00)

