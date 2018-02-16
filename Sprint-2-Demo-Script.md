Hello and welcome to Team 7316 Sprint 2 Demo. We are developing a mobile friendly Angular web application to connect people looking to volunteer for nonprofits with opportunities in the Atlanta area. 

In Sprint 2, **our goal is to have an application with a map where nonprofit organizations may post events on and where volunteers may search for event**s. The rest of this demo will be motivated by the user stories for sprint 2 included in our iteration plan.

Here is the current form of our application which now contains volunteer events created by our new create event dialog. 
**User Story 1**: As a nonprofit I want to post a new event so I can notify users of events I am hosting. 
If a user is currently logged in as a nonprofit, they can click the hamburger menu where there is now an option to post a new event. Selecting this option, will bring up the new edit event dialog. The nonprofit can then fill out the name, location, and contact info for the event. To finish, they must press the submit button.
Now the event appears on the map as well as in our database.
 
**User story 2**: As a nonprofit I want to look at the events I am hosting so I can keep track of my events.
If the user is a nonprofit, they can click on the hamburger and now there is an option to view their events. Pressing this button will bring up the view events dialog. You will notice that the event listed here is the same one that we created earlier.
 
**User story 3**: As a user, I want to access search functionality of the application so I can search for events.
If the user is currently logged in, they can click the filter menu in the top right corner of the application to access the search functionality. The user will be presented with a dialog which has several search options. 
 
**User story 4**: As a volunteer I want to search by date so I can find volunteer events when I am available.
Once the user has opened the search dialog, the user can select the date range drop down menu to select a date range they wish to search in. The user selects a start date and an end date from the date picker, and may select apply to search on that parameter. Events matching the date criteria are now displayed on the map.
 


 
 
 
**User story 5**: As a volunteer I want to search by location so I can find volunteer events near me.
Once the user has opened the  search dialog, the user can select the location drop down menu to select a location they wish to search in. The user inputs the address and a distance they want to search with into the form. The user may select apply to search for events near the inputted location. Events matching the location criteria are now displayed on the map.
 
**User story 6**: Filter, Search, and Insert Query Engine
A big challenge for this sprint was developing search functionality that is robust, easy to incorporate into new components, and can be layered to search on different parameters all at once. This will become important as we continue to address searching functionality in later user stories. This is achieved by developing a search as a service and injecting the service into new components.
 
Once the user has opened the search dialog, the user can select the date range and location they wish to search with simultaneously. Additionally, the user may select categories of events by selecting the category drop down and using the checkboxes.  When the user selects apply, all of these search parameters are combined and only events matching all of these criteria are displayed on the map.
 
 
 
 
Thus we have demoed the four user stories for sprint 2. From Team 7316, thank you for watching.
