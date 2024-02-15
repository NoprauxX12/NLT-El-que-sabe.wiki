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
- The system shall provide the user with the ability to sign up for the app as a freelancer by providing their name, email, cellphone number, password, birth date, profession or occupation indicating the services they want to offer, academic information, description, department, city, and a profile photo, contingent upon acceptance of terms and conditions.

- The system shall provide the user with the ability to sign up for the app as a client by providing their name, email, cellphone number, password, birth date, main services they are interested in from the app, department, city, address, and a profile photo, contingent upon acceptance of terms and conditions.

- After user registration, the system shall provide them with the ability to log in using their email and password.

- After successful login, the system shall provide clients with the ability to search for services by typing keywords or professions related to their needs.

- After successful login, users shall have the ability to click on their profile to edit their information.

- After successful login, clients shall have the ability to post offers or jobs they need to be done, including a photo, title, description, department, city, and address.

- After successful login, freelancers shall have the ability to add previous works to their portfolio, including a photo, title, and description.

- After successful login, freelancers shall have the ability to edit the information submitted during registration, including additional fields such as RUT, and edit previously added works in their portfolio.

- After successful login, clients shall have the ability to edit the information submitted during registration, as well as the offer posts made on the platform.

- The system should validate user-submitted information during registration and login processes, ensuring accuracy and preventing unauthorized access.

- After successful login, the system shall load the home page based on the type of user (freelancer or client), displaying relevant features and functionalities.

- After specific interactions (e.g., clicking on a profile), the system shall display the profile page with all relevant information based on the user type (freelancer or client).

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