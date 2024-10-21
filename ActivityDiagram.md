<!---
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
-->

## Swimlane Activity Diagram
This is the Swimlane diagram for the main triage activity, where the major actors are represented as swimlanes.

![Swimlane Activity Diagram](https://www.plantuml.com/plantuml/png/PP3DRW8n38JlUGfBlS0hi1UgbcChH7c1a9XTgub3OmTffJnypGySskFEpdpZoLhKLsqvkRxrIiZQtLLognt-D1I5VIK_uk1M6rQizq-mVyt4_f9ed7IiVkwVhGhsIp2NCyBfneDZBVbXNxqLZYteW-BPfrb81aT7M6pl2KQC0bhWJ48AczqII631PGaw8LyQGYWPEO9FYfKjPuLQqQkfEZZHSdAO164neoolTC5AfGbaZ1Hy0inOH-Gm_wL_XGbZIsZ5jmkUCm-fONylGKkrdQyn4vCerkVMu2l-Rt--Z0zsg5SZV-m7XnpfQEWJyNStnGoHn51X0fyFBNaE3zhQp2sdNm00)

