This document outlines the mandatory process for contributing code and documentation to the Jerusalem Employment Hub project.

---

## 1. Branching Strategy
To maintain a stable main branch, all work must be performed in dedicated feature branches.

### How to open a branch:
1. Source: Always branch out from the latest version of main.
2. Naming Convention: Use the prefix feature/ followed by a descriptive kebab-case name.
   - *Example:* feature/auth-otp-logic or feature/directory-ui-update.
3. Creation: Use the GitHub Web UI (Branch dropdown -> Type name -> Create) or Git CLI:
   git checkout -b feature/your-feature-name

---

## 2. Pull Request (PR) Requirements
A Pull Request is required to merge any change into the main branch. A PR will only be accepted if it meets the following criteria:

### Acceptance Checklist:
* Reviewer Approval: At least one peer review (Approve) from a team member is mandatory.
* No Conflicts: The PR must have no merge conflicts with the main branch.
* Linked Issue: The PR description must include the keyword Closes #X to link and automatically close the relevant Issue.
* Code Standards: - Variables and comments are in English.
    - Code follows the SOLID principles defined in our [Coding Conventions](link-to-page).
    - No sensitive data (API keys/secrets) is included.

---

## 3. The Review Process
1. Submit: Once your work is committed, open a PR and assign a teammate as a Reviewer.
2. Feedback: Reviewers should check for logic errors, naming consistency, and adherence to requirements.
3. Refactor: If the reviewer requests changes, the author must update the branch before the PR can be approved.

---

## 4. Merging to Main
Merging is the final step of a task. 

### Merging Rules:
1. Permission: Only the author or the Team Lead should perform the merge after receiving an Approve status.
2. Method: Use "Squash and Merge" (preferred) to keep a clean history, or a standard "Merge Pull Request".
3. Cleanup: Immediately after merging, delete the feature branch to keep the repository organized.
4. Verification: Ensure the associated Issue in the Project Board has moved to the Done column.