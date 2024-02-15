> # 1. Introduction
>> ## 1.1 Purpose
>> ## 1.2 Scope
>> ## 1.3 Product overview
>>> ### 1.3.1 Product perspective
>>> ### 1.3.2 Product functions
>>> ### 1.3.3 User characteristics
>>> ### 1.3.4 Limitations
>> ## 1.4 Definitions
> # 2. References
> # 3. Specific requeriments
>> ## 3.1 External interfaces
>> ## 3.2 Functions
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
>> ## 3.3 Usability requeriments
>>> ### Performance:

- The system should be able to handle concurrent user logins and registrations without significant latency, aiming for response times of under 2 seconds for most operations.
- Database queries should be optimized to ensure quick retrieval of user information and search results, with a target response time of under 1 second.
- The system should be able to handle a large number of simultaneous searches and interactions, ensuring scalability to accommodate potential growth in user base.
>>> ### Security:

- User passwords must be securely stored using hashing algorithms and encryption techniques to prevent unauthorized access to sensitive information.
- The system should employ secure communication protocols (e.g., HTTPS) to protect user data during transmission over the internet.
- Access to user data should be restricted based on role-based permissions, ensuring that only authorized personnel can view or modify sensitive 
information.
- Regular security audits and penetration testing should be conducted to identify and address potential vulnerabilities in the system.
>>> ### Reliability:

- The system should have a high uptime percentage, aiming for at least 99.9% availability over a given period, with scheduled downtime for maintenance communicated to users in advance.
- Data backups should be performed regularly to prevent data loss in the event of hardware failures or other unforeseen incidents.
- Error handling mechanisms should be in place to gracefully handle unexpected system failures and provide informative error messages to users.
>>> ### Usability:

- The user interface should be intuitive and easy to navigate, with clear instructions provided for each step of the registration, login, and profile editing processes.
- The system should be accessible to users with disabilities, complying with relevant accessibility standards (e.g., WCAG) to ensure equal access for all users.
- Support for multiple languages and localization options should be provided to accommodate users from different regions.
>>> ### Scalability:

- The system architecture should be designed to scale horizontally and vertically to accommodate increases in user traffic and data volume over time.
- Load balancing mechanisms should be implemented to distribute incoming requests evenly across multiple server instances, ensuring optimal performance under heavy load conditions.
- Database sharding or partitioning strategies should be employed to distribute data across multiple servers and prevent bottlenecks in data retrieval operations.
>>> ### Maintainability:

- The system should be well-documented, with clear documentation provided for developers, administrators, and end-users to facilitate troubleshooting, maintenance, and future enhancements.
- Modular and loosely-coupled architecture should be adopted to allow for easier maintenance and future upgrades without disrupting the entire system.
- Code versioning and revision control systems should be utilized to track changes to the source code and facilitate collaboration among development team members.

>> ## 3.4 Performance requeriments
>> ## 3.5 Logical database requeriments
>> ## 3.6 Design constraints
> # 4. Video
> # 5. Project Management