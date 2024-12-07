# Sequence Diagrams
Feel free to right click the diagrams and open the image in a new tab for better visibility!

## Patient Booking Triage

![](https://www.plantuml.com/plantuml/png/ZPBFRl8m3C3lUGgB-_S2FNnYmD1ssXyOTzEwA29DkZZPjBTVcc2rT6ZQ0UJ8F-TdErroG1zYPnJMmNbuO_AgHnzqhNkq0HPxh_54p-ct06JO3z4rSK2Z6mpQsGUqZI6VmSFbSCrkCE0HcTP6amqPtApAuPRs9LAyU7EerD0W_FjV-gZWgISBA-VEK0eWjvUJ0pNG5MmqzmQ_1Dawt_suQAkD0HU3GA_q7ed3U9NCKy5btf514oG6pIMl041gacSKZTk2NQnhOcwZKHaN5yXAAjYHRMOjGN0WQynbGayj0i1TVRRkqr1pwX8oyvIb5ilq-XNMPt2jY3DLAdCu4PNSRnPvXBMphVPTcTora-5JUEmqSqeeCapJNJxQZxzkyzvxvs-PvVddBAiqjbgcl-7x_mO0)

## Nurse Triage

This sequence diagram shows the triage process, starting with the patient creating a triage request and ending with an appropriate action from the nurse. The nurse and patient were both primary actors in this use case, hence the use of multiple actors. The patient begins with creating a triage request. The nurse then gets their request from a queue and begins to evaluate based on the patient's decription of symptoms. The nurse adds their own notes to the request before choosing another course of action. If the symptoms are serious, the nurse can send an emergency response team to the patient. If the symptoms are less serious, but still require attention, the nurse can book an ER appointment for the patient. If the symptoms are minor, the nurse can finish conclude the appointment, where their notes will be sent to the patient as a recommendation of further actions (e.g. see a pharmacist).

![Nurse Triage](https://www.plantuml.com/plantuml/png/pLVDZjis4BxpAQO-PG4RsAHDVuYWI85j2n_gfjdj0p3Is24WKQf8fTq-VKc9OzEafhQ37dhPfQblllaVZTvQfmOtjetueX_KeLNWiFiRt32YSDer24-3LWU4TqDNeRL2gCfr0wnsus1n1Sg22IVeXXe7U7alFdIZgTNm32ivOMRvdt_Vpk33g2FsrRseEkE6hl7G6VNuR1ssgmZuybxyCUA8nyU_XLyJJV8xWhzAsHwqxPMhFZxYy4bNI8IlKymFVTzfureqBeDzdS9sdTDxNIcdEvFZNejQEVL1sM3YEm_nN0_nXa3Vf14Xq7bC-bDClhsd-4Ra39ZF4VFT4VFZBq_JSsmTcVHA249llf-P9LG3AXSJyLCtj2_k0eF-v2ydY9Xm7a-Y4ceVmKOzfp9Bn9tPww5DKSHLv5I2gki46Tcs3nAqSMl_Pzz9U7I3DeSxKUEvXRCBNc7JO1LoOM6bJcmWJ-Sf97j_e39wUV8sCqfaluFTGN8vPYKuhSFPmHTkkjdMarUBCcMfHD747mcdSmW6wu2OkY_GcZab1tGx_Cj55Mcc0q0ODZkyO8Qz78U-wnV2zMQpoN1diShnNAIydKbMY09a37SkiIcTbS14kZI1gk6059XjdOPclo3b_IGngl7eOOsCu4MFAIj7mhi5hKnbnJi9yL2eFHKFqr6SHC8EfFhVYfMARwhPuum96hQ--TdwP-IYmbaqTvAQ9gdyj56oqRNh7DfhUqN2sDTdiu6td0r5RXqpY2HOTAcD9lm5IMFogl521d_UW16gSLJ8O11h2xfjiTO17VvNgW7b79embhDvH7EKNiZlqR_HRJ6MejIR3Kd556TYSGvdAYYLXOuaWSL2409hwboaAACrrn9vVJ5lg4WCCjDqN26ITrDfPVACPnAbtEGpBy5d9NNgTfNOEYwkT55mtJ5S_4loLYfkXvDWmZMDaL_t95k-0HaAYXQJl6KXsfuozIzQj5OTiDY0UFNNxd2fBA-6Q0Gs5eyabJBmfz8k32FmPtLQcfbEJzRgQxly97AXmrDkfrlq9H3ci3-jmJtt_ZUQiOK4zkHlrv0DJHeBYzy0kH-yhbmDDohMvKlINprqOOUNCFzF8hLe5JTjUZKuNUbUUVALIWGJy-97X4yTVP8aGyVVYbmZrMbuk9pM6YyGi5qScpZ1opHVTpdNxMrCuZUtSAdvzYwUFfcfkTRmVsbgD7NvfR3NHjkFSvrUk_l4-Pvi99UN2gAyzIDiMdmd7PSsRg2LMvwt-gM5cxAOVUw-HpisZlSipygjugKLV77lpekRk6yix5JVPvKqIAwaiuAzNE3_KKc_HLEFRVCF)

## Log in

This is the sequence diagram for the user entering their credentials to log in from the log in page. The user enters their credentials and they are compared to what is available in the database. If there is a match, the user is "logged in" and sent to the homepage. Otherwise, the user is told there wasn't a match.

![Login](https://www.plantuml.com/plantuml/png/bP51QiCm44NtEiMGLGBf1RGe8Grj0raKGWumaIP684j1CtBnxIjPSMYxQAZ1MDB__FSrth1WajnxXKPYWlQScEOb8BUjEiSSBAOH5leGEnVUJlj5LRlib8b1KlH5GcEAJuwK1cTeCfGZJeEoA7X6fXgwczSDiDigfIRAqtFDqy3vt3jvIMGfY4FFonNKYcv0eGbPtkfkuHfGXFghJCsMkKJjBMWNP0rr4x0dq4T9BdHhk2BpPqnsFbdTa-UkgdrB_cwhOQ3aBkFtCly6AFG2KpdWR0mnNxA_KUwNzbK_DdcvcczOvwB1Ehvw70-FBU-nfm_igCYAFDCDcyC3y2iwJ_OlRdNaL8CfMAKi_HwRfH-_Q5DikVTV)

## Create Account

This is the sequence diagram for the user creating a new account. A user enters credentials and the credentials are checked by the database to see if a similar account exists. If there is no similar account, the account is created and the user is redirected to the login page.

![Create Account](https://www.plantuml.com/plantuml/png/bP5BQWCn38RtFeN8AeNs0bwKf0qjXIuA8GTGR34OF7QmvBIvVJNZ68Ok6c8moFAlJmzjMB187QD19xb0EmUcRW9oUvfZhibZkS3AlXP2eQrpwfBtmyTgKWqr69UJb1nLWkrpJ-KS7Cq2TN4v6u-2HsG2FRk5hOhTYp5pigVd2MU1wt4CSasq8y4GUVqmrHhEA3Jdr3lf6zs2MzQshafBE1BOlPIGXaSu8VDtBhvx5hI606EQeLIjo4BWUsWQ7GMk4U0pCQGiG3-1vGyOlR-7t8FxSB35pii8EUshSyGwdZwHQP8MVE1JnCls7l5d7aBwme7qdo9JRwTrmRSgUSCGoQz7ObP6R-2Vkcw7KlB6qtBl_RbSt4PbTOo_)

## Support Ticket

This sequence diagram depicts the sequence of interactions involved in support tickets, from initiation by the user to management by the admin. The admin always starts by viewing a support ticket and can then optionally add more details or mark the ticket as closed. The support system acts as an intermediary between the user, admin, and database by encapsulating the interactions and managing the flow of information among them.

![Support Ticket 2](https://www.plantuml.com/plantuml/png/fLDDRnCn4BtxLrWzfL8hBHy5QG-eD16e5mIO_W0ddaOMNdlN7XVoxx4zcyMrYahWaeqyRzvxCy--3YWzni4mkKFd-Lq0pvrNwVT5nxOkMYNzeHn_qxllW1_lRhaCFEwZdd4lExPp5hqpNCHnT1x58I0C6IR437hLiIb214uiNyh_19Zc-kkEAOboAmFm3VqfzStD3BYgtBnNWxQFxCZVTjvqD0gXviEt7MDbjCjtnNhFi-M4cnslpdEJVf08fSxoJmRdffuh7KOZ3oJvmVbXTTxGXRWTD19W0oYr2Gcpq0YH53qaUeAiOkg-LRpN5Y-ujlUEzmAzjllAY12CUf9POo0TEnlucIIAdcFvdkNvyRZcAoP45iH6xvpEqpvxBfLQpIIyf--nF56LcCdVNAD1crMiYuHQEtkl_I2pmQIae1wXtkI9xHG5eo0JXImE7ZJy-0G_QTbrSgNEPBNo1YepqJ9LRNAPVdHZpJYnYL_EP8-MKhkSgjtkuIXMmokrX6ARcuMqoI7Hri0bov2Ox6VlzXv2lbXreQpdE5lFirfbA8ugaRLv_pdJIgTjEk6Dr6RRG6TfsKXN3wVHRMxKad0P_1yev5EtQcTSWB-uKZLkUOdqlU0xDmnWCJpzcElGrcuO3I2erN-5zHL2D1XESl9STiHvKd1huqBxZay8xPbs2a51GEyE7DarM1K7ymi0)

## EMT Response

This is the sequence diagram for the EMT's response to the nurse sending a request in the triage diagram. For clarity, the EMT actor in this scenario could represent a team of EMTs or a team leader. Upon rejecting the request, the request is sent to the next closest EMT team determined by the location of the request and the location of the nearest available EMT.

![EMT Responds to Request](http://www.plantuml.com/plantuml/png/fPDFRniX4CNlV8gHJuxKIjiqwM4FLT8whNne3_tp0J2C6oGM762tyhSlmqwoAXBQDBqWP7xl-Ss3lOb9XZGELaYLV82xBpz0Hi0XWGyQ0xpfnC6FJijmXfs99vdK_UUVUuBqhz4mTTa9vLqAtZv1tp5CHc41OvWOV4kWjQYIyIx2Hdx3Xn5ZWlvHnpziI1ZmWNLNjOw2zdafd5poNbqBBPCyo8Ymuqt9S63WkkDHDsHnQzE61xvau5qd1FczVZzFsCDay7SLRtj1BcQI2GibQ249ANlGcRRoN8dsxkYtpOalXCQ_FOMq2QHIU4eGPgXADX-kPIhzr_1JW_0AsfaMHp8Hj90ZNKmF4TFTaBOvqbv3Rrp66Q2wUnXFEYlR4ozukS1Y-66Cvst3vp7nSimrSDstPS2FtXrD62Iz57B2QeJwejQLN6VL_T4u4-zHFxFz2b-cQNMyTFBL_rSjd_YVNrBCkfQhiJ5lKLdZiF5M-VIPTLNqFxzG-g1BUqvNYhPNgy3TdEKb_QrBQVOSKjpaPHpi7m00)