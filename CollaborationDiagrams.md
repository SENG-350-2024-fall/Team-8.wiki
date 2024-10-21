# Collaboration Diagrams

## Triage

This is the collaboration diagram for the triage process. The patient starts by creating a triage request. The request is placed into a queue where the nurse will pick it up and add their notes based on the symptoms described by the patient. Afterwards, the path of action branches slightly. The nurse can choose to send an emergency response team to the patient _or_ simply book an appointment for the patient. Either way, the results of the triage are sent to the patient after the nurse concludes the triage.

![Collaboration diagram for triage process](http://www.plantuml.com/plantuml/png/bLJ1Kjim4BthApGSMcS6CjW1GZCTXfQqdHmA5EYDYspBe1bRSgKrRVw-iYH7YkqmoSsMtdkx-xIxrmg8XAOg4J0eARuHPKbI8GammV6IaHT9Abm8YP-a_g7uNegCAeKGoK2V7jqsKj4ZJ1JcxLTtVAy5A0TpKTjlb8g6vqIkyT72iApYZzyhItzf6Ce41obAZR2NZsi5j3Bt89bQgr34nTYMgLkPFmrjw4RaL_jdDSn546N9bCukUtsayerb5fGpfUHR0FfIru9ng7Ii44VgUXjtAu0LB3FMXK0ke0Nc14XA5FMPBzs93PjggRAaMKjNc-I_2sdhB_H7v-wtdq_cZ5OGaeA27gWkLO5LzcSzT52PBSd_8-IU3P-S65Fn0Z_p67_-GAGKVqzI0I2ggqnI0jId6asU-Mo-GO6ehzhm9LbRp0DLJGcgXPsTZi524wEAAgL96XnVJkFfvM64P3hVcu1CYRfKssQcs6IBJV8yADEPireUOyOBqLPzqVTcl71a8-XOvabDfDa-jiQdVTGBXNkNHnuAkputqcTzaguZ0YEyohNgPV--5lMMLfuQdVCHdUtyFesavn5Xp3ZUNKddh0NE-y2cpWdGY7ZX2JABfqsLTsrwCQ9_I_zjOhJIix7UQ0LNl13Hv1Yx8yUnfvetC3GJl62oiXdfvg8gwXfsnxZqXjJ1artmO4hDU0swfM2SgLURGAJz6BRoV0z3Uktk7Jx6nE4qwdpqHVeRO62IeZmF7GexpEv7EmY3TZJJsZt2NU77oB72xJGRj20FsVrrCZy0dKmlzaDZX3v-bOHdhpXUuEwbiNlgpTlaJDcQNIx9c663Fa6MPWJydLVPiKVUqw4LUFxPmLcadZoo8Txb-cUt_FSDlYiwhMZYBKuME9WEV2EfMUiRcqbT1p6IQRB7X25BCdH_xZLcXsdagQUEBUDnNj-U9B1tt9vj7NHDUTvK9VeF)

## Log In

This is the collaboration diagram for the user log in. The process is fairly linear; the user enters their log in credentials. Based on whether the credentials match an account in the database, the user will either be notified their credentials are incorrect or be given access to their account and redirected to the homepage.

![Collaboration diagram for log in process](https://www.plantuml.com/plantuml/png/bPBDYk90483l_HIDXyK55Onx2ek8XjqHvY28Do-LT1aQEbsXkgBuzjETZFFZoC3aL3zVLRuAMGK1bgvnIgmur1jo3afY44jU5nPgXaQVYFKprTRh7LE58IW5bSJYy1m2ta8DOKXLIPqtm5SzollH_uVjA7NhpggAl32vs8AgYfpiaS-smXw8fS1dPK2WX81fQV4U9w9OAzM_P3fDwtIkZtwk__u2PhfCInAXPXcwih6oOJJenO8Buzz7_sSsdsLlf52xD3Qq3gwzuhwhqd4tSF48VA86Tr3Z06NVRFi7rdKSGHKTa-fmM9BDxcL119jM-hbn5v2tHkVMoqIdn4E3EjyBMrzFT0iXN8ZDhV9gE_yauhxSapqYaYEQg3Yu9SjYdGmNzuPdP7kwVlYSFzPKQeNUf5_j1G00)

## Log Out

This is the collaboration diagram for logging out. It is a straightforward process where the user confirms a log out in the gui before being removed from their session and placed back to the log in page. There are no alternative paths for this process.

![](http://www.plantuml.com/plantuml/png/RP7FIWCn48VlynIX1saFFVX73qLAgGjI42pMtdgPpOvB8CtKoQJIjpTfiBBYdcPdldo_2Lb4HT6qzw1EFPadzXvR5bJ7mJGEUy6z-M0nBznpKhCMjXGZ05hDtVfj8_sK1cFzXPPJw51EPZIhPv-tgr4Pzyc1vQ32Fi_GsWpgXkJeB9s1t8foX0uLMunKhCrlNOXc2N1EcKwBRcPsuTeyNg48VqrRLkNzt7F_clIDFXD57KzsuVv2A1_cdOi7ZwUwsYRPSgj2FGmeeSu9MNtd3Bgmnfx64yYH9RdkMS9l_WyVfqYowipC1Stgku6w8fTa0rLNnCsoI6__Igqdb4sc7OU16c11eIkl-0q0)

## Create Account

This is the collaboration diagram for creating a user account. The user enters their prefered account credentials (username and password) and confirms their selection. The credentials are checked for a duplicate username in the database. If there is a duplicate user, then the database notifies the user that the account creation failed along with the reason. If there is no duplicate user, the account is added to the database, the user notified of the success, and the gui redirects the user to the log in page.

![Collaboration diagram for account creation process](https://www.plantuml.com/plantuml/png/bP11Qy8m5CVl-HJ1mr2OXLPFCiHfsHZi88WtBwz9LW9f8k-zAdxxnROMAMDeJsdV__to-tT53CXrvGHRTaPkWdDG10IsmSlSGebGoP-0ybsfK7kM6pJjS8j16I8XG76Sjy-UpEqeWTfNKSH53NYHeqMpRJhMv_vhT4sLjHKgUCRWOWJQuSxWoIhJ1E8dmfFGm500cIiylpl7HBuMehbiEhtYv48UV2hVNW0ndAT5O0xLakgYijnTdXi6wsWyEVXvaYQpFipXkDIMZWukNVHMULUhsBXVcV-ryXrAwxTGcZQL9Ta3u8zeOlIuYl2uAHSxHklBYOXDOg6kVjCf6tPIzpzqN9D13rMFU9L783e7r3sqSHzOmJyzioGTP1zIxvoZVRvkp6T3SqjFMwT31cZz14I8bV6whjml)

## Support Ticket

This is the collaboration diagram for a user creating and submitting a support ticket. The user enters the ticket details in full and submits it. The ticket is added to the database and ticket queue for an admin to resolve later. The user is then notified of the ticket creation being completed. It is assumed that the ticket fields are validated before being sent.

![](http://www.plantuml.com/plantuml/png/bP2xxzCm4CTt_nKteVmaEl2625LL6u6wWKotBfVOhIniNte-2_M_9xPRXlAGcEBuFj-7RvC4MNBmIfnu2plo7aTY54SH1eTdnW0dOj1vdea5lhdfknNOiMtC5wR9fgGKJh9WXsHPZPIZGRxMloRuVDW39iZdxDH4KPZytL9VazXGfbghIxRPtaA-bdEvloY3WYCc2qCxrEjXkrXvRwTI9Dr4PI1AbMHOhMeWz72CB-3ZCsIc7wkHH2YiImkSv5QYUph6bxyGeNbjN9ezNflh9-9Ga5UFBYcFmKc31YleV2hSXxzRrSrPiwDuSXpg4hidLNgMlbhNjgz_QrjLpQ7BoVBUGE-YF0SNJmIz5dRnl2I__zzahKkkrDWt_uoziyEsmcyVOJIcmyP2txvtoQKgtlr98HLiprbujR7HvE1_0W00)

This is the collaboration diagram for an admin resolving a support ticket. The admin gets the next ticket in the queue, changing the ticket to an "in progress" state. The user is notified of this while the admin works on completing the ticket. When the ticket is reolved, the admin can mark the ticket as finished with optional notes to send to the user. The ticket is moved to a "resolved" state and the user is then notified that their ticket has been resolved (or not, in which case the notes would explain why). Finally, the admin is shown confirmation that the ticket has been changed to a resolved state.

![](http://www.plantuml.com/plantuml/png/dPDFRzim3CNl-XGw3Icm04twtnYAhZ4mv39iythhXR5OGvWaEXArBjz-bXotY96csIw94pq-_Xv5tmK6pz4QmPeDoWKP0olom9gSB3Kq7gny8Y-hsBRaMVxKzIza-GC3cPXLtppL688GK7CdV0ZenOgYK-0t-LTVykLXAI78s4GjQdBioGocrIOmsdHQLM8TCUAspVVqdFvV2mKCAmWeo-41WYplEojZi4uWOLkK3lYLuBEoskqWG4B8iFsX48bIJgSPJXRoqSrcyjC7y9wUfqpjhTAXDR3fNPQkIznu365oqYbltbPsGug6Evb8ngb1LVNsfqVPmpPGqN-dRjVlTXjNVPGrMOkEWomgzjer9wAg4WndbgiNnnKnaxqDuuZNUnHvS1D8dqjLIEqotUKUvO9iQv1HJOQ-vNrkV34MDyWzyeJxIIXPzCQNEwb70H_TpTWfjWeOzytlwZZfWBhEf6VZefRQD9XpkGCgyb1I6RpiqRZojyRdh_Xd29gGpjw-qX8PjDcx2ETZvzfGm5VR-O4DNYIfMf1xqjxcLxsx6zXTqVbXyk7gXnkQpVyhnSMX5EykSefv-eynnHqw5QqHVm40)

## Dispatch Request

This is the collaboration diagram for an EMT handling a dispatch request (sent by the nurse in the triage). The EMT will check the request and decide whether or not they are equipped to handle it. In the scenario where the EMT can not handle the request, the request is sent to the next nearest EMT to the request location and the process starts again from step 1. In the scenario that the EMT can respond to the request, the EMT accepts the request on their UI and the system ensures the EMT will not get assigned requests while they are resolving the current one. Upon finishing the request, the EMT interacts with the ui to declare the request as complete. The request is then marked as complete and the EMT is then marked as open to further requests. Just like the sequence diagram, the EMT actor can represent an EMT team or a team leader in charge of organizing requests.

![](http://www.plantuml.com/plantuml/png/bPHFRzim3CNl-XH43aC6BC6ifFiJ34MxjXjos0xxS-k5jfXMW2mb4fqYttwoumYOxSR8nJ3C7nyV7uFS14RFLMa4QpO4TyuOp9r7rix2lSOdZoLid8_lOOjSFCClsbKKM0WiE7wdaaNkAglG7nBq_UyQC81wghGed6NlJAhz9h_N1JNruFUnRWmLzRm04spLONN2sm-JclUqw-0FF_x0AZwQCjPU53Bc60ZksvTcKDwwdTGDj-Oe5t4fH7p2RDPuXHKysWo-l47ltSiiTyoklDvhUkcucRvzj39nxBRNAW863nrkRJTk-kfEKMGnp-QzWLWKjEKqwaXz6Xftsv1tpcwqBvkRdV3FNT6DjZeya-h8PiiXtMyjt5UMVRkA2gCj9U4ZTZKOpn7zNrRKqJSd27xVdA0s9i-daYx_3iRo_NXPSjdxiUZIx5F7uj8CvKY6vrUIy-K5uSPGwt0zxLAsY-xuGFnGyfHANYjOQSkf3rIUsfRTjcgha6dq1_vXkA-Venm5aosCNfEngu5zlbRXa4wQ3G0_NSj04esQiXMLGo5PbHOSFPGGDv6l_rd_0G00)