# Use Case Templates:

UC1 – Upload Event-
Primary Actor: Coordinator
Precondition: User has valid Permission

_Main Flow_

* Coordinator selects “Upload Event”.
* System displays event form.
* Coordinator enters event details (title, date, location, description, contact).
* Coordinator submits the form.
* System validates input.
* System saves event in the data store.

Post Condition:
Event is successfully stored and available according to system rules.

Exceptions:

E1: Missing or invalid fields → System displays error message.

E2: Permission not granted → Access denied.

UC2 - Publish Article-
Primary Actor: Manager
Precondition: User has valid Permission

_Main Flow_

* Manager selects “Publish Article”.
* System displays content editor.
* Manager enters article details.
* System validates input.
* System stores article.

Post Condition:
Article becomes available to intended users.

Exceptions:

E1: Missing required fields → Error message.

E2: Unauthorized access → Operation denied.

UC3 – Manage Event-
Primary Actor: Coordinator / Manager
Precondition: User has valid Permission

_Main Flow_

* User selects existing event.
* User edits details.
* System validates changes.
* System updates event data.

Post Condition:
Updated event is saved.

Exceptions:

E1: Invalid input → Error message.

E2: No permission → Access denied.