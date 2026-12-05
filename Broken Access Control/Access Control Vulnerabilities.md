# What is access control?

**Access control** refers to the restrictions in an application that decide who a user is and what actions and resources that user is allowed to access. It depends on two other mechanisms: authentication, which confirms who the user is, and session management, which keeps track of that user across requests:

- **Authentication**: confirms that a user is who they claim to be
- **Session management**: recognizes which later HTTP requests come from that same user.
- **Access control**: decides whether that user is allowed to perform the action they are attempting.

<img width="781" height="461" alt="image" src="https://github.com/user-attachments/assets/a15eaa16-7b22-498a-947a-474691be2f5e" />

**Broken access controls** are common and often a critical security vulnerability. Designing and managing access controls is a complex, ever-changing problem, because business, organizational, and legal requirements all have to be turned into a technical implementation. Humans have to make these design decisions, so the chance of error is high.
