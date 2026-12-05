# What is access control?

**Access control** refers to the restrictions in an application that decide who a user is and what actions and resources that user is allowed to access. It depends on two other mechanisms: authentication, which confirms who the user is, and session management, which keeps track of that user across requests:

- **Authentication**: confirms that a user is who they claim to be
- **Session management**: recognizes which later HTTP requests come from that same user.
- **Access control**: decides whether that user is allowed to perform the action they are attempting.

<img width="781" height="461" alt="image" src="https://github.com/user-attachments/assets/a15eaa16-7b22-498a-947a-474691be2f5e" />

**Broken access controls** are common and often a critical security vulnerability. Designing and managing access controls is a complex, ever-changing problem, because business, organizational, and legal requirements all have to be turned into a technical implementation. Humans have to make these design decisions, so the chance of error is high. There are 3 types of access controls:

### 1. Vertical Access Controls

Vertical access controls restrict sensitive functionality to specific types of users. With vertical access controls, different types of users can use different application functions. For example, an administrator might be able to modify or delete any user's account, while an ordinary user cannot perform those actions. Vertical access controls can also be detailed implementations of security models that enforce business policies such as separation of duties and least privilege.

### 2. Horizontal Access Controls

Horizontal access controls restrict access to resources so that each user can reach only their own. With horizontal access controls, different users can access different subsets of the same type of resource. For example, a banking application lets a user view transactions and make payments from their own accounts, but not from any other user's accounts.

### 3. Context-dependant Access Controls

Context-dependent access controls restrict access to functions and resources based on the current state of the application or how the user has interacted with it. These controls stop users from performing actions in the wrong order. For example, a retail website might prevent users from changing the contents of their shopping cart after they have paid.

## Examples of Broken Access Controls

Broken access control vulnerabilities occur when a user can access resources or perform actions that they are not meant to be allowed to.

### Vertical Privilege Escalation

If a user can reach functionality they are not permitted to use, this is called vertical privilege escalation. For example, if a non-administrative user can access an admin page and delete user accounts, that is vertical privilege escalation.  

**Unprotected Functionality**: At its most basic, vertical privilege escalation happens when an application does not protect sensitive functionality at all. For example, administrative functions might be linked from an administrator's welcome page but not from a regular user's page. Even so, a user may still be able to reach those functions by browsing directly to the admin URL. For example, a website might host sensitive functionality at the following URL:

```URL
https://insecure-website.com/admin
```

This might be accessible by any user, not only administrative users who have a link to the functionality in their user interface. In some cases, the administrative URL might be disclosed in other locations, such as the `robots.txt` file:

```URL
https://insecure-website.com/robots.txt
```

Even if the URL isn't disclosed anywhere, an attacker may be able to use a wordlist to brute-force the location of the sensitive functionality. In some cases, sensitive functionality is hidden behind a less predictable URL. This is an example of what is called "security by obscurity." However, hiding functionality is not effective access control, because users can discover the obscured URL in several ways. Imagine an application that hosts administrative functions at the following URL:

```URL
https://insecure-website.com/administrator-panel-yb556
```

This might not be directly guessable by an attacker. However, the application might still leak the URL to users. The URL might be disclosed in JavaScript that constructs the user interface based on the user's role:

```JS
<script>
	var isAdmin = false;
	if (isAdmin) {
		...
		var adminPanelTag = document.createElement('a');
		adminPanelTag.setAttribute('href', 'https://insecure-website.com/administrator-panel-yb556');
		adminPanelTag.innerText = 'Admin panel';
		...
	}
</script>
```

This script adds a link to the user's UI if they are an admin user. However, the script containing the URL is visible to all users regardless of their role

**Parameter-based access control methods**: Some applications determine the user's access rights or role at login, and then store this information in a user-controllable location. This could be:

- A hidden field.
- A cookie.
- A present query string parameter.

The application makes access control decisions based on the submitted value. For example:

```URL
https://insecure-website.com/login/home.jsp?admin=true
https://insecure-website.com/login/home.jsp?role=1
```

This approach is insecure because a user can modify the value and access functionality they're not authorized to, such as administrative functions.
