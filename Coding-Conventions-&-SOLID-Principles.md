This document defines the coding standards and architectural principles for the Jerusalem Employment Hub project. Following these rules ensures code maintainability, readability, and scalability.

---

## 1. Naming Conventions
To keep the codebase consistent, we use the following naming patterns:

* **Variables & Functions:** `camelCase` (e.g., `userEmail`, `calculateEventDuration`).
* **Classes & Interfaces:** `PascalCase` (e.g., `AuthService`, `IUserRecord`).
* **Constants:** `UPPER_SNAKE_CASE` (e.g., `MAX_LOGIN_ATTEMPTS`, `BASE_API_URL`).
* **Files:** `kebab-case` or `PascalCase` depending on the framework (e.g., `user-profile.component.ts`).

---

## 2. Comments & Documentation
* **Language:** All comments, variable names, and documentation must be in **English**.
* **Style:** Use JSDoc style for functions to describe parameters and return values.
* **Content:** Focus on **"Why"** something is done, rather than "What" is being done (the code should be self-explanatory).
    * *Bad:* `// increment i by 1`
    * *Good:* `// We increment the retry counter to prevent infinite loops during API failure.`

---

## 3. SOLID Principles Implementation

We strictly follow the SOLID principles to avoid "Spaghetti Code":

### S - Single Responsibility Principle (SRP)
* Each class or function should have only **one reason to change**.
* *Example:* Don't create a function that validates an email AND saves it to the database. Split them into `validateEmail()` and `saveUser()`.

### O - Open/Closed Principle (OCP)
* Software entities should be **open for extension, but closed for modification**.
* *Implementation:* Use Interfaces and Abstract classes. If we add a new user type (e.g., "Volunteer"), we shouldn't have to change the existing login logic.

### L - Liskov Substitution Principle (LSP)
* Subtypes must be substitutable for their base types without breaking the application.
* *Implementation:* If a function expects a `User`, it should work perfectly with an `Employer` or `Coordinator` without unexpected behavior.

### I - Interface Segregation Principle (ISP)
* Clients should not be forced to depend on methods they do not use.
* *Implementation:* Create small, specific interfaces instead of one large "God Interface".

### D - Dependency Inversion Principle (DIP)
* Depend on **abstractions**, not on concretions.
* *Implementation:* High-level modules (like the UI) should not depend on low-level modules (like a specific Database). Both should depend on interfaces.

---

## 4. Pull Request (PR) Requirements
Before merging code into `main`:
1.  Ensure all variables are properly named.
2.  Confirm that English comments are present where logic is complex.
3.  Verify that the code does not violate SRP (Single Responsibility).