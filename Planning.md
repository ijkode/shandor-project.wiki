### • UML

![](https://github.com/ijkode/shandor-project/blob/main/Uml.png?raw=true)

------------------------------------------------------------------------------------------------------------------
### • Use Cases

| Use cases elements  |                          Details                             |
| ------------------- | ------------------------------------------------------------ |
| Name                | Fill Application                                             |
| Brief Description   | This use case let the user\proffesional submit an application|
| Actors              | Private Person/Proffesional                                  |
| Preconditions       | The user need to perform login (login must be correct)       |
| Basic Flow          | * Click on choose relevant project button <br> * Fill details in the empty blocks <br>  * Add necessary jpeg and pdf files <br> * Click submit button|                          
| Alternate Flows     | Click back button                                            |
| Exception Flow      | If the user details are wrong, an error message will appear  |
| Post Conditions     | Perform Login                                                |



------------------------------------------------------------------------------------------------------------------
### • Functional requirements

1) Support different web browsers - Chrome, Edge.
2) Only professional users will have permissions to submit applications for all projects.
3) Private users will only be able to submit applications for the academic studies assistance project.
4) Private users will only be allowed to submit one application per ID, Professional can submit unlimited amount. 
5) Supported files for the applications - pdf and jpg formats.
6) Automatic E-mail verifications will be sent to applicants at various stages - after submission, after approval/reject from supervisor, etc.
7) Only a user logging in with Supervisor permissions will be able to review applications.

------------------------------------------------------------------------------------------------------------------
### • Non functional requirements

1) The Fill Application page should have several non-optional fields, i.g. ID, full name, date of birth, etc.
2) The automatic E-mail verifications will be sent up to 12 hours after the application status has been updated. 
3) After pressing Submit, the application has to be saved into the DB in under 1 minute. 
4) Any error messages in the Fill Application process will be shown in both Hebrew and English, in red font.
5) The website will be easy-to-use. This requirement will be considered as fulfilled if the head of the organization (Galit) and the assisting social worker (Yael) both can operate the all the functions in the website using only the built-in instructions.

------------------------------------------------------------------------------------------------------------------
### • Risks Management

| The Risk | Risk Type | Probability | Response | Severity |
| -------- | -------- | ----------- |------------------- | -------- |
| Lack of coordination between group members | Development | Medium | We will talk twice a week to be coordinated | Medium |
| Change requirements | Development and Product | Low | Expectation management with the client | Low |
| Working with new tools in an unfamiliar environment | Technology | High | Getting familiar with the software tools used for development by attending classes, hands down experience, and various tutorials | Medium |
| Customer will not be satisfied with the final result | Product | Low | Initiate meeting at each stage of the development process to get the customer approval and changes | High |
| Late feature changed from the customer | Development | Low | We will try to apply the feature in the system | Low |
| Delays in schedule | Development and Product | Medium | Work in agile to measure the team performance and plan correctly | Medium |

------------------------------------------------------------------------------------------------------------------
### • Architecture and Design

      High Level Architecture
![](https://raw.githubusercontent.com/ijkode/shandor-project/f2bd1491242b514cee372b009bc118f758bb2ed4/Architecture.png)

      Database Architecture
![](https://raw.githubusercontent.com/ijkode/shandor-project/f2bd1491242b514cee372b009bc118f758bb2ed4/database1.png)

![](https://raw.githubusercontent.com/ijkode/shandor-project/f2bd1491242b514cee372b009bc118f758bb2ed4/database2.png)

![](https://raw.githubusercontent.com/ijkode/shandor-project/f2bd1491242b514cee372b009bc118f758bb2ed4/database3.png)