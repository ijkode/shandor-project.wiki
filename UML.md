### UML

![](https://raw.githubusercontent.com/ijkode/shandor-project/db9d55ba181e2c6f8c4f050fb522047b97b6eca1/Uml.png)


### Functional requirements

1) Support different web browsers - Chrome, Firefox, Explorer, Edge.
2) Mobile optimization.
3) Only professional users will have permissions to submit applications for all projects.
4) Private users will only be able to submit applications for the academic studies assistance project.
5) Private users will only be allowed to submit one application per ID, Professional can submit unlimited amount. 
6) Supported files for the applications - pdf and jpg formats.
7) Automatic E-mail verifications will be sent to applicants at various stages - after submission, after approval/reject from supervisor, etc.


### Non functional requirements

1) The Fill Application page should have specific instructions regarding how to fill the application. 
2) The Fill Application page should have several non-optional fields, i.g. ID, full name, date of birth, etc.
3) The automatic E-mail verifications will be sent up to 12 hours after the application status has been updated. 
4) Only a user logging in with Supervisor permissions will be able to review applications.
5) After pressing Submit, the application has to be saved into the DB in under 1 minute. 