Requirements:
 
- Functional: 
   1) it's a site 
   2) Add event - only coordinators and manager can add an event. after creating one they can send to relevant employer the invitation of the event by mail. an event must has logo of the center, name of the center, name of the event, date and hour of the event, location, details
   3) Manage event - only the coordinator that create the event and manager can modify or delete the event.and once modified/deleted sending mails about it to the participants to the event
   4) articles - the manager and the coordinators can publish relevant articles on the site. employer can propose articles and the manager has      to validate the article to be published 
   5) validation - validate the articles proposed by the employer, event that we uploaded from databases, sites etc  

 - Non-Functional: 
   1) Scraping: the system shall scrap from 4 different site articles that are relevant to employment every week.
   2) the system shall scrap from the sites of the centers (if exist) and scan new event that are relevant for employment every end of day
   3) to login to the site as manager, coordinator or employer they'll receive a OTP (one time password to their mail)
  

Risk assessment:
   1) that the logo will be expensive - out off the budget 
   2) bottle neck for events and articles waiting for approval
   3) leak of information that wasn't allowed by the user to be shown
   4) Michal add new requirements to the system like new actors and who view them  
  