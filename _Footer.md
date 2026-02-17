# Use Case Tamplates:

UC #1: Request Contact Disclosure (Double Opt-in)
* Description: An Employer requests to view a private phone number in the Directory.
* Actors: Employer (Requester), Coordinator & Target Employer (Approvers).
* Main Flow:
   1. User searches for a contact in the Directory.
   2. User clicks "Request Private Phone Number".
   3. System notifies the relevant Coordinator and the owner of the number.
   4. Both parties provide approval via the portal.
   5. System reveals the number to the requester.

UC #2: Create/Update Annual Event
* Description: A Coordinator adds a new event (job fair, workshop) to the calendar.
* Actors: Coordinator, Manager.
* Main Flow:
   1. User navigates to "Manage Events".
   2. User fills in mandatory fields: Name, Location, Time, Description.
   3. User uploads a logo for the event.
   4. System publishes the event to the Employer's view.

UC #3: Content Bot Moderation
* Description: Admin approves an article scraped by the bot or submitted by an employer.
* Actors: Manager (Admin).
* Main Flow:
   1. Admin logs into the "Pending Content" dashboard.
   2. Admin reviews the article headline and source.
   3. Admin clicks "Approve for Publication".
   4. The content bot displays the article on the Guest/Employer home page.

UC #4: Manage Access Whitelist
* Description: Manager adds a new authorized email to the system.
* Actors: Manager.
* Main Flow:
   1. Admin enters the "Whitelist Management" section.
   2. Admin adds a new email address and assigns a Role (Employer/Coordinator).
   3. System triggers an invitation email with a temporary password link.

UC #5: Generate Monthly Statistics Report
* Description: The Manager generates a report on center activity.
* Actors: Manager.
* Main Flow:
   1. Admin selects "Generate Reports".
   2. Admin chooses the date range (e.g., last 30 days).
   3. System compiles data on event registration and directory views.
   4. System exports a PDF/Excel file for the Manager.

![תמונה1](https://github.com/user-attachments/assets/dd366002-6e25-41d4-93d8-4d710a3fb31b)

# Project Risk Assessment:

Risk 1: Privacy and Data Security
* Description: Unauthorized exposure of employers' personal phone numbers.
* Impact: High.
* Mitigation: Implementation of a Double Opt-in mechanism and encrypting sensitive fields in the database.

Risk 2: User Engagement
* Description: Employers might find the platform unnecessary or hard to use.
* Impact: Medium-High.
* Mitigation: Providing immediate value through the automated Content Bot and simplifying the event registration process.

Risk 3: Content Accuracy
* Description: The automated bot might scrape irrelevant or offensive information.
* Impact: Medium.
* Mitigation: All bot-generated content remains in "Pending" status until an Admin/Manager approves it.

Risk 4: System Access Control
* Description: Unlicensed users gaining access to the internal directory.
* Impact: High.
* Mitigation: Strict Whitelist validation where only pre-approved emails can register and log in.

Risk 5: Technical Maintenance
* Description: Challenges in maintaining the web scraper if external site structures change.
* Impact: Low-Medium.
* Mitigation: Modular code design that allows quick updates to the scraping logic.
