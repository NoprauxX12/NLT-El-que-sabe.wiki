> # Week 1

>> ## Product Vision Board
>>![myS S - Product Vision Board](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/e2f92607-9a6a-4970-84bd-fc174672fe4f)

>> ## MOSCOW
>>![myS S - MOSCOW](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/157763552/56432c31-bd4a-4747-80ff-ffb5638ef02d)

> # Week 2

>> ## Domain Model
![image](https://github.com/NoprauxX12/New-Logic-Technology--MyS-S/assets/119500225/1d135bb9-969d-44ad-9720-8cfa0d3fade9)

>> ## Requirements
| # | Requirement | Description |
|---|-------------|-------------|
| IFR1 | The system shall provide the user with the ability to sign up on the app as a freelancer by name, e-mail, cellphone number, password, birth date, profession or occupation that tells the services that wants to offer, academic information, description and a profile photo, if and only if, accepts terms and conditions. | **Input requirement** |
| IFR2 | The system shall provide the user with the ability to sign up on the system as a client by name, e-mail, cellphone number, password, birth date, main services that would like to take in the app, address, and a profile photo, if and only if, accepts terms and conditions. | **Input requirement** |
| IFR3 | After a user signs up, the system shall provide them with the ability to log in by e-mail and password. | **Input requirement** |
| IFR4 | After the OFR5 is completed, the system shall provide the user of type client with the ability to write in the search bar the services that they need or the professions according to the problems they have. | **Input requirement** |
| PFR1 | If the user wants to submit their information collected in the PFR1 or PFR2, then the system should validate whether the terms and conditions were accepted or not. | **Processing requirements:** |
| PFR2 | After a user tries to log in, the system should validate the existence of the e-mail in the database. | **Processing requirements:** |
| PFR3 | If the validation of the PFR2 is true, then the system should validate in the database whether the password is correct or not. | **Processing requirements:** |
| PFR4 | If both PFR2 and PFR3 validations were true, then the system should load the home page based on the type of user that has logged in (freelancer or client). | **Processing requirements:** |
| PFR5 | After a client writes in the search bar of the IFR4, the system shall look up for matches of freelancers in the database that have that profession or that offer those services. | **Processing requirements:** |
| PFR6 | During the system search in the PFR5, the system should organize the results in order of ranking points. | **Processing requirements:** |
| OFR1 | If the validation of the PFR1 is false, then the system should show on screen a reminder for the user to read and accept the terms and conditions if they want to sign up on the app. | **Output requirements:** |
| OFR2 | If the validation of the PFR1 is true, then the system should show on screen a message saying that the registration was successful. | **Output requirements:** |
| OFR3 | If the validation of the PFR2 is false, then the system should show on screen a message saying that the user does not exist. | **Output requirements:** |
| OFR4 | If the validation of the PFR3 is false, then the system should show on screen a message saying that the password is incorrect. | **Output requirements:** |
| OFR5 | After the PFR4 loading was completed, the system shall show on screen the home page based on the type of user that has logged in (freelancer or client). | **Output requirements:** |
| OFR6 | After the search in the PFR6, the system shall show on screen a list, from top to bottom, of all the results. | **Output requirements:** |
| PFR1 | After a freelancer signs up, the system should save into the database the information collected in the IFR1, if and only if, the validation of the PFR1 is true. | **Persistence requirements:** |
| PFR2 | After a client signs up, the system should save into the database the information collected in the IFR2, if and only if, the validation of the PFR1 is true. | **Persistence requirements:** |
