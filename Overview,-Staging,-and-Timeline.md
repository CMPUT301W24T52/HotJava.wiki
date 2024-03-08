# Staging
```mermaid
%%{init: { 'logLevel': 'debug', 'themeVariables': {'fontSize': '30px', 'fontFamily': 'Inter'}, 'theme': 'dark', 'timeline': {'disableMulticolor': true}}}%%
timeline
	title Hot Java Staging
	section Design, Prototyping and Implementation
	  Splash and Home Screen 
		: Splash Screen
		: Home Page
		: Notifications
		: My Events
		: Other Primitive Functionality
	  Implementing User Types
		: Admin 
		: Organizer
		: Attendee
	  Designing Database
		: Implement Users Collections
		: Implement Events Collections
	  Event Actionable Content 
		: Event Details interactions
		: Event Check-in's
		: Adding and Removing Events
	section Implementation, Integration and Testing
	  Implement QR Properties
		  : Integration with DB
		  : Client-side Scanning feature (attendee)
		  : Client-side display QR Feature (organizer)
	  Integration of Group Components
		  : Ensuring app component "Plug-and-play"
		  : Integration into "Main" activity
		  
	  Refine Existing Design
		  : Contemplate area in need of refinement
		  : Evaluate program flow
		  : Consult with team
		  
	  
	  
	section Completion and Further Refinement
	  Items to Revisit
		  : Colorway
		  : Layout (sharp vs rounded)
		  : User Friendly?
```




# High Level Program Flow
Subject to change

```mermaid
%%{init:{"flowchart": {"useMaxWidth": "true" }}}%%
flowchart LR
	HomePage --> User
	User --> |attendee| AHomePage
	User -->|organizer| OHomePage
	HomePage -->|admin| adminPage

	AHomePage --> EventsPage --> MyEvents
	MyEvents --> CheckIn
	MyEvents --> SaveEvent
	AHomePage --> Profile

	OHomePage --> CreateEvent
	OHomePage --> ViewEvents
	
	ViewEvents --> EditEvent
	ViewEvents --> DeleteEvent
	ViewEvents --> EventAttendeeList

	adminPage --> ManageEvents
	adminPage --> ManageUsers
	
```
