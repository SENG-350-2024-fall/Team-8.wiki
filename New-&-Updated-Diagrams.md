# TO DO
- Create class diagrams for the design patterns used in Milestone 3
- Update previous diagrams and the system description as needed
  - Include rationale for the changes

## Milestone 3 Class Diagrams

[User Creation Factory and Decorator Patterns](https://www.plantuml.com/plantuml/png/jPL1ZnCn38Nl-HLHJwsMLd2jKBM5WZW0Mh65kqcihhKpIOazB0ZwtqdJcNeaMYueFJL-Btdnbuboom99khOnHaWQj6_1IKm_BGHlD-XYWZoqTo22AR0nhW5c-van3SvVnkRV3Gi8EUiIWk1HdwROuDBUIwAmUsO3jACHja2D3lV0_1IJrmhiifk2P2somDaxMvPmSp06lh8aS69rJ_rcvkEmKqK3pwLng5Q7uDwZuJeFKqlC50ClxNjYUNbILoSGuFtTsJ5LywY3xv6yEGmmCrp281P_20O_D7BerOzTOhoYRUBn2Aw8RpvihoXhtrBuIxl4KnlHRw57t6MvFulIzWwbdF5qfhI6Ue5_IO1TyLCGhHNa5zqZy5d-J_HAGgSeat_sVkDYO4dT4VvKESnqtTVb5cp9FQ9KMFuJVkkGPPie0wom_XV2fpoVOu3c7V7ncbT8UHNZutg_ZnIanL2HquPu3-8UAYHKFO9re_Ih1Dox1_HTKsF_LPYFdvtvV5K4k-pV73RN5fuyNomcTh7ulIf_NqpAH6FCBGP_VFl-0000)

[Database Client Singleton](https://www.plantuml.com/plantuml/png/hLJ1Jkim4BpdAwo-Iwg-_a1KeG8zq1DLomrnS9qbNN1iurqZ8SI_uxGk3I5gfK8kYNPdPcT7iQV4qdEeTPOfBOd4JB9SIu9hZM1Ol6SYFkE8ObJY7vhuPHGK7TntbBEU2u7xihAHvODYw_Elrd3R6oLA1JnFqYr8xvHHn8e6amyFCqQFm6gJWocTHHFfA_Pegl_2EiOulX2twoTGZUJ2sne99hl2nOxkB74FkupZUwXB81T58P63YpXOWhA-F5l4XJu3M7PqJkqXOmo_rqahtQ5wXh-mjP6crB1ep2NDjeAoTGq7-UEUpWwORLLfk7oLgEKQDV9R7WZyl6K4ARKr5EBAMWtIz0csVhaPqZRp9Rm48ARyX_lxXpO-Pe1WJkDkB3bagOy0Ko0T1xdVlTjxbGcoOic1ZkJyaMMTypyPZqMdL8Z1Aj8ri3LYVo4CicmAfcmkaay0)

[Account Validation Chain of Responsibility](https://www.plantuml.com/plantuml/png/fLFHIWCn47pVhmXzgaX-u2YbYYrzggBW-_Qoj2UvH3Txj53ltuqUnK8kOZIFmypiiBDP146MhhK0jSKGr3FQng0qtgtH6KkiJg3Ykmua6phAT3_0LSgy6i46xQ2PChrr5AHIzziNgYNoRxstXEwBfLsqNsVTeGV0RH36MbGcAq0QV_QkjNgCanicish8cl1DKfMAGycPa5C--21eLvvRb29T37ZmR9w4oUraNwBTO4lb4vSjDhPSThEZKVe8N-lvnSwNp9wZGFRi3-5yFzbDdtvv2ltPATdyc0_MjU-StA7WZrxvDefpfUtyCLMciU90iS5_9abQ7Knci-MnfjTFU3w7VkmalDOgHIirkVZC4u05ETEr5Zu0)

## Changes to Previous Diagrams

The previous diagrams did a good job guiding the implementation of the Mister Ed. system. However, the Sequence diagrams for the triage process needed to be updated to reflect the logic the triage used. For starters, the patient and nurse interacted with the triage independently; the sequence diagram had both actors in it, which implies that there is some sort of real-time interaction between the two. So, the triage diagram was split into user and nurse. In addition, the triage diagram was overly specific, which meant our implementation didn't match the exact process described. So, the sequence diagrams were made more broad to allow less-specific implementations while still guiding the general data flow. There were also some changes to how we were sending data within Mister Ed, like using the same form for the triage to be used in the request for dispatch, which meant the triage sequence diagram needed to be updated.

Besides the changes to the triage diagrams, there weren't many updates made to previous diagrams. It would have been a good idea to update the overall class diagram for the system to include some of the new design patterns shown above, but that is something we would need to discuss for Milestone 5.