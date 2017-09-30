Just a scrap sheet for notes for team volunteer. All team members welcome to contribute / update / correct.
----

***SCOPE***
1. Volunteer reporting by SMS
	- Step 1: Support current solution
		- send correctly formatted message with codes to report on events
		- single case and aggregate reporting
	- Step 2: better parsing
	- Step 3: Parsing with validation by user
	- Step 4: Machine learning / speech recognition (voice messages)

	
2. Volunteer Feedback	-> 
	- Automated feedback
		- variation
	- Customized by CBS Project	
	- Volunteer info that is part of an alert -> provide feedback
	- supporting multiple languages
	- Daily updates to the volunteers



***DEPENDENCIES***  
* Project deployment  
	- Subset of Health events valid for this CBS Project
	- SMS gateways
		- We MAY need to know which gateway to use for which volunteer (or it might be handled by sms gateway component)

* Volunteer Administration  
	- Forms to register volunteers
		- phone provider
		- phone type?
		- GPS location 
		- SMS gateway to reach this subscriber
		- Opt in / opt out of status updates


***BASE DATA NEEDED BY THIS CONTEXT***
1 Receipt and processing of Case Report  
    - List of valid Health Events for this CBS Project
    - SMS Message fields and formatting rules for parsing 
1 Feedback to volunteer
    - Volunteer information (language preference, sms gateway, feedback preference)
1 Alert event subscription
    - generated alerts might provoke feedback to a number of volunteers. How can we identify which volunteers provided data to an alert? Or which volunteers are in the same area as an alert, and should get some feedback based on the alert.

