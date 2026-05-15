<img width="785" height="559" alt="arc" src="https://github.com/user-attachments/assets/a601c2a1-6f71-4c82-b931-5e826e69d86e" />


## _Architecture Notes:_

The diagram presents the main structure of the system: Presentation/UI, Domain Services, Data Layer, and Backend.
Most of the relationships are shown visually in the diagram, so this section focuses only on the parts that require additional explanation.

### _Ownership and Authorship:_

To support permissions and data ownership, the data model uses explicit user references.

```Event.createdBy``` stores the ```uid``` of the user who created the event. This allows the system to know which coordinator or admin created the event and helps control who can update or delete it.

```Article.authorId``` stores the ```uid```of the user who created or approved the article. This is especially important for content that comes from the scraper and later needs manager approval.

In general, managers/admins can manage all records, while coordinators should only manage records they created or records assigned to them.

### _Employer Contact Management:_

Employer contacts are represented by the ```Contact``` entity in the diagram.
Each contact includes basic employer information such as name, phone, email, and category.

The ```assignedTo``` field links the contact to the coordinator responsible for managing it. This helps clarify that contacts are not just free-floating records, but are connected to a responsible user.

### _Double Opt-in Privacy Flow:_

Private employer information is separated into the ```PrivateInfo``` entity.
This prevents sensitive contact details from being exposed directly through the public user profile.

When a coordinator wants to view private information, the system creates an ```AccessRequest```.
The request stores:
```bash
requesterId
targetId
status
timestamp
```

The ```status``` field tracks whether the request is pending, approved, or rejected.

Only after approval can the requester view the private information.

### _Cross-Cutting Concerns:_

Some logic is shared across several parts of the system and is not represented as one specific class.

These concerns include:
```bash
Validation
Error handling
Security rules
Audit logging
```

Validation is handled before saving data.
Error handling is done through service-level ```try/catch``` logic and UI error handling.
Security is enforced using Firebase Auth and Firestore Security Rules.
Audit logging is used for sensitive actions, such as changes to private access permissions.

Content Scraper Flow

The ```content-scraper-bot``` creates or populates article content in the backend flow.
Scraped content should not be treated as automatically approved. The intended flow is:
```bash
scraper creates article content
manager/admin reviews it
article is approved and published
```

This keeps the public content controlled and prevents unreviewed scraped data from being displayed directly.