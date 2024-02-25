> # Week 1

>> ## Product Vision Board
>>![El Que Sabe - Product Vision Board](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/7d38fec7-39e5-419d-9067-c2e8930315d2)


>> ## MOSCOW
>>![El Que Sabe - MOSCOW](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/3ce3f598-e047-419b-9c5c-701a645f4b6d)

>> ## Mock-Ups
>>> **Home Pages:**
>>>![El Que Sabe - Desktop  No Registered](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/5b821f85-1ba7-4153-8cc0-0ed64c12b121)
>>>![El Que Sabe - Desktop  Registered as Client](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/9363be03-858c-41e6-8cf8-10e1830ad659)
>>>![El Que Sabe - Desktop  Registered as Freelancer](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/756945e1-a443-45c8-ad71-b58b9dfbe601)

>>> **Log in:**
>>>![Log In - Cliente](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/201085eb-3df5-4523-a75e-c3a049219dff)
b5350125e)
>>>![Log In - Freelancer](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/bbe02d33-6281-46f9-a442-f1ec03d7825a)

>>> **Sign Up:**
>>>![Sign Up - Cliente](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/d02c5f02-3536-4489-97ab-1f6b943c077e)
>>>![Sign Up - Cliente (2)](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/7875edfa-fc88-4da0-8df9-8d49a06500e3)
>>>![Sign Up - Freelancer](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/5a2abfb5-cfde-4963-988d-326bc2a46c8e)
>>>![Sign Up - Freelancer (2)](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/46219bb9-c282-43b6-885c-be193f669550)

>>> **Profile:**
>>>![Profile - Freelancer](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/01d45d0d-d452-4a9d-a98d-458d6a8d5dad)
>>>![Profile - Client](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/f1385e80-eb5f-4fc0-8269-86c43897d907)

>>> *Atributions:* All the images used in the designs were taken from [https://www.freepik.es](https://www.freepik.es)

> # Week 2

>> ## Domain Model
![image](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/119500225/7108d10e-b90a-4e0a-a887-78ddb8e33f1c)

>> ## Requirements
| #    | Type         | Requirement                                                                                                                                                                                                                                                |
| ---- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IFR1 | Input        | The system shall provide the user with the ability to sign up for the app as a freelancer by name, e-mail, cellphone number, password, birth date, profession or occupation that tells the services that wants to offer, academic information, description, department, city and a profile photo, if and only if, accepts terms and conditions. |
| IFR2 | Input        | The system shall provide the user with the ability to sign up for the app as a client by name, e-mail, cellphone number, password, birth date, main services that would like to take in the app, department, city, address and a profile photo, if and only if, accepts terms and conditions.                                      |
| IFR3 | Input        | After a user signs up, the system shall provide them with the ability to log in by e-mail and password.                                                                                                                                                   |
| IFR4 | Input        | After the OFR5 is completed, the system shall provide the user of type client with the ability to write in the search bar the services that they need or the professions according to the problems they have.                                                   |
| IFR5 | Input        | After the OFR5 is completed, the system shall provide the user with the ability to click on their profile if they want to edit it.                                                                                                                      |
| IFR6 | Input        | After the OFR5 is completed, the system shall provide the user of type client with the ability to post offers or jobs that they need to be done, by a photo, title, description, department, city and address.                                                    |
| IFR7 | Input        | After the OFR8 is completed, the system shall provide the user of type freelancer with the ability to add previous works to the portfolio, by a photo, title, and description.                                                                            |
| IFR8 | Input        | After the OFR8 is completed, the system shall provide the user of type freelancer with the ability to edit the information submitted in the IFR1, the additional fields of important information, RUT, and also the previous works added in the IFR7.                                                                     |
| IFR9 | Input        | After the OFR9 is completed, the system shall provide the user of type client with the ability to edit the information submitted in the IFR2, also the offer posts made in the IFR6.                                                                    |
| PFR1 | Processing   | If the user wants to submit their information collected in the PFR1 or PFR2, then the system should validate whether the terms and conditions were accepted or not.                                                                                          |
| PFR2 | Processing   | After a user tries to log in, the system should validate the existence of the e-mail in the database.                                                                                                                                                   |
| PFR3 | Processing   | If the validation of the PFR2 is true, then the system should validate in the database whether the password is correct or not.                                                                                                                            |
| PFR4 | Processing   | If both PFR2 and PFR3 validations were true, then the system should load the home page based on the type of user that has log in (freelancer or client).                                                                                                  |
| PFR5 | Processing   | After the client writes in the search bar at the IFR4, the system shall look up for matches of freelancers in the database that have that profession or that offer those services, and also that are in the same city.                                       |
| PFR6 | Processing   | During the search in the PFR5, the system should organize the results in order of ranking score.                                                                                                                                                       |
| PFR7 | Processing   | After the client clicks on their profile at the IFR5, the system should load the profile page based on the type of the user that has logged in (freelancer or client).                                                                                   |
| PFR8 | Processing   | During the loading of the PFR4, the system should look up for the offer posts with the same city information, if the home page loading is for a freelancer user.                                                                                       |
| PFR9 | Processing   | During the loading of the PFR4, the system should look up for freelancers profiles that have the same city, if the home page loading is for a client user.                                                                                          |
| OFR1 | Output       | If the validation of the PFR1 is false, then the system should show on screen a reminder for the user to read and accept the terms and conditions if they want to sign up on the app.                                                                     |
| OFR2 | Output       | If the validation of the PFR1 is true, then the system should show on screen a message saying that the registration was successful.                                                                                                                    |
| OFR3 | Output       | If the validation of the PFR2 is false, then the system should show on screen a message saying that the user does not exist.                                                                                                                           |
| OFR4 | Output       | If the validation of the PFR3 is false, then the system should show on screen a message saying that the password is incorrect.                                                                                                                          |
| OFR5 | Output       | After the PFR4 loading was completed, the system shall show on screen the home page with a search bar, a default 8 freelancer list obtained by the PFR9, a post offer and a profile button, if the type of the user is client.                                                                                           |
| OFR6 | Output       | After the PFR4 loading was completed, the system shall show on screen the home page with a search bar, only one random offer post of the PFR8 list, that they can take and make an offer or that can reject; and a profile button, if the type of the user is freelancer.                                                |
| OFR7 | Output       | After the search in the PFR6, the system shall show on screen a list, from top to bottom, of all the results.                                                                                                                                         |
| OFR8 | Output       | After the PFR7 loading was completed, the system shall show on screen the profile page with all the information collected in the IFR1, ranking score and reviews, and also additional fields for important information, RUT, and previous works portfolio, if the type of the user is freelancer.                                  |
| OFR9 | Output       | After the PFR7 loading was completed, the system shall show on screen the profile page with all the information collected in the IFR2, if the type of the user is client.                                                                             |
| PEFR1| Persistence  | After a freelancer signs up, the system shall save into the database the information collected in the IFR1, if and only if, the validation of the PRF1 is true.                                                                                      |
| PEFR2| Persistence  | After a client signs up, the system shall save into the database the information collected in the IFR2, if and only if, the validation of the PRF1 is true.                                                                                         |
| PEFR3| Persistence  | After a client posts an offer, the system shall save into the database the post with the information submitted in the IFR6.                                                                                                                            |
| PEFR4| Persistence  | After a freelancer adds a previous work to their portfolio, the system shall save it into the database with the information submitted in the IFR7.                                                                                                 |
| PEFR5| Persistence  | After a freelancer edits their information in the IFR8, the system shall update it in the database.                                                                                                                                                     |
| PEFR6| Persistence  | After a client edits their information in the IFR9, the system shall update it in the database.                                                                                                                                                        |

> # Week 4

>> ## High-Level Design
>> ![myS S - High Level Design](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/e5321fdf-4695-4b25-b62b-df744beefd84)


