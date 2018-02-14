## Video
![Sprint 1 Demo video](https://drive.google.com/open?id=10T1QEMC626R-pSV3MFekHzD8o-yW228g)
<br>
<br>

## Script
<br>
Hello and welcome to Team 7316 Sprint 1 Demo. We are developing a mobile friendly Angular web application to connect people looking to volunteer for nonprofits with opportunities in the Atlanta area. In Sprint 1, our goal was to implement registration, sign in, and sign out functionality for volunteers and nonprofits. In addition, we began work on user roles and permissions. Specifically, we created different landing pages for volunteers and nonprofits upon signing in. The remainder of this demo will be motivated by the user stories for sprint 1 included in our iteration plan.

[Cut to APP]
As you can see, our application features a map that currently contains hard coded volunteer events. By selecting a marker on the map, you can see the name of the event. The work in developing this was completed last semester.
User Story 1: As a volunteer I want to register so I can save favorite events. To register as a volunteer, a volunteer selects the hamburger menu and presses the sign in / register button. This brings up the sign in / register dialogue. The volunteer user then selects the register tab.
 
Currently, there is a checkbox to switch between the volunteer and nonprofit registration forms. The volunteer will leave the checkbox unchecked and fill-in the required fields, as indicated by the asterisk.
 
Upon registering, the volunteer appears as a new entry in the authentication Firebase database as well as a new User entry in the Cloud Firestore database. This is so the app can understand what permissions the volunteer has inside the app.
 
Inside the application, the volunteer can now select the hamburger menu and observe a new option to navigate to a favorites page of the volunteer’s favorite events.
 
User story 2: As a volunteer I want to login so I can access favorite events. Assuming the volunteer has registered with the application but is not currently logged in, the volunteer again selects the hamburger menu and presses the sign in / register button. Upon opening the sign in/register dialogue, the volunteer is already on the signin tab and so enters their email and password.
 
If the email and password combination are not correct, the volunteer is notified as such. Upon successful entering of email and password, the volunteer is logged into the application. Now logged in, the volunteer can select the hamburger menu again and see the option to see favorite events. 
 
If the volunteer wants to sign out of the application, the volunteer selects sign out and is signed out of the application with an appropriate message indicating as such.
 
User story 3: As a nonprofit I want to register my organization for the service so I can post events to notify the public. To register as a nonprofit, a nonprofit selects the hamburger menu, presses the sign in / register button, and selects the register tab just as before with the volunteer. Now, the nonprofit will check the box and the fields necessary to register appear. Not all the fields are necessary, those required are indicated with an asterisk.
 
Note, nonprofits are required to enter several more fields than volunteers since they will be posting public events for volunteers to find and attend. Additionally, we believe this will help provide a layer of security to ensure that nonprofits are who they say they are.
 
Upon registering, the nonprofit appears as a new entry in the authentication Firebase database as well as a new User entry in the Cloud Firestore database. This is so the app can understand what permissions the nonprofit has inside the app.
 
Inside the application, the nonprofit can now select the hamburger menu and observe a new option to navigate to an events page for that nonprofit.

User story 4: As a nonprofit I want to login so I can gain access to the application for posting events. Assuming the nonprofit has registered with the application but is not currently logged in, the nonprofit again selects the hamburger menu and presses the sign in / register button. Upon opening the sign in/register dialogue, the nonprofit is already on the signin tab and so enters their email and password.
 
Similar notification messages as seen before appear depending on whether login is successful.
 
Thus we have demoed the four user stories for sprint 1 regarding user registration and login for volunteers and nonprofits. From Team 7316, thank you for watching.
