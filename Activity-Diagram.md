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