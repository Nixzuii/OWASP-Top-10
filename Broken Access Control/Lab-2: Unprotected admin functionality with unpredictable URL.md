# CTF Writeup: Unprotected Admin Functionality with Unpredictable URL

| | |
|---|---|
| **Platform** | PortSwigger Web Security Academy |
| **Challenge** | Lab: Unprotected admin functionality with unpredictable URL |
| **Category** | Web Security → Access Control |
| **Difficulty** | Apprentice |
| **Vulnerability** | Broken Access Control (Vertical Privilege Escalation) + Information Disclosure |
| **Objective** | Access the admin panel and delete the user `carlos` |
| **Status** | ✅ Solved |

---

## 1. Challenge Description

The lab has an unprotected admin panel at an **unpredictable location**, but the location is **disclosed somewhere in the application**. The goal is to find the panel and use it to delete the user `carlos`.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/bb27e288-107c-4b76-8e27-d2a1198103ed" />

---

## 2. Reconnaissance

I launched the lab and browsed the target, an online shop ("We Like To Shop"). There is no visible link to an admin area, and the URL is not guessable by name.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/96a8554a-fc16-49fe-8804-37cdc0d0d1d5" />

---

## 3. Enumeration

### 3.1 Checking `robots.txt` (dead end)

In the previous lab, `robots.txt` disclosed the admin path, so I checked it first:

```
GET /robots.txt
```

The server returned **"Not Found"**, so there was nothing to leak here.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/7ba924c5-611a-4a1c-9fb1-fe2e8f922a29" />

### 3.2 Inspecting client-side source code

The lab says the URL is disclosed *somewhere in the application*. I opened browser DevTools (**Sources** tab) and inspected the homepage HTML (`(index)`).

Inside an inline `<script>` block I found admin-panel logic that builds an "Admin panel" link only when `isAdmin` is true:

```javascript
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-3pwst3');
    adminPanelTag.innerText = 'Admin panel';
    topLinksTag.append(adminPanelTag);
    var pTag = document.createElement('p');
    pTag.innerText = '|';
    topLinksTag.appendChild(pTag);
}
```

The admin link is hidden from regular users by client-side logic, but the **hardcoded path is shipped to every visitor**: **`/admin-3pwst3`**.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/fb58fd90-7626-40f1-9f2d-bfdfa19d9204" />

> 💡 The `isAdmin` check only decides whether the link is *displayed*. It does nothing to stop a user from requesting the URL directly.

---

## 4. Exploitation

### 4.1 Accessing the admin panel

I navigated directly to the disclosed path:

```
https://<LAB-ID>.web-security-academy.net/admin-3pwst3
```

The panel loaded **without any authentication or authorization check**. It lists all users with a **Delete** link next to each:

- `wiener`
- `carlos`

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/96140d34-b03c-4f6a-af18-1151dba85593" />

### 4.2 Deleting the target user

I clicked **Delete** next to `carlos`. The application responded with **"User deleted successfully!"**, and `carlos` was removed from the user list.

---

## 5. Proof of Solve

The lab banner shows **"Congratulations, you solved the lab!"** and the status changed from *Not solved* to **Solved**.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/3dd34c35-cdcc-49a2-8035-e69038b5d4a8" />

---

## 6. Attack Chain Summary

```
Homepage source  ──►  /admin-3pwst3  ──►  Delete "carlos"  ──►  Lab solved
(JS info leak)        (no access control)  (privileged action)
```

| Step | Action | Result |
|------|--------|--------|
| 1 | Browse the lab homepage | No admin link visible |
| 2 | Visit `/robots.txt` | Not Found (dead end) |
| 3 | Inspect page source in DevTools | Found hardcoded `/admin-3pwst3` in JavaScript |
| 4 | Visit `/admin-3pwst3` | Admin panel accessible to unauthenticated user |
| 5 | Click **Delete** on `carlos` | User deleted, lab solved |

---

## 7. Root Cause

1. **Missing access control:** the admin endpoint performs no authentication or role check, so any visitor can use admin functions.
2. **Security through obscurity:** the application relied on an "unpredictable" URL as protection.
3. **Information disclosure:** the secret path is hardcoded in client-side JavaScript delivered to every user, and the `isAdmin` check runs in the browser, where the user controls it.

---

## 8. Remediation

- **Enforce server-side authorization** on every admin endpoint. Verify the user is authenticated and holds an admin role before processing the request.
- **Never treat an obscure URL as a security control.** Hidden or hard-to-guess paths will be found through source code, logs, referrers, or brute force.
- **Don't expose sensitive paths in client-side code.** Keep admin routes and role logic on the server, and don't ship them to unprivileged users.
- **Deny by default.** Restrict access unless explicitly granted.
- **Authorize actions as well as pages**, so the delete function itself checks permissions.

---

## 9. Key Takeaways

- Unpredictable URLs are not access control. Anything sent to the client can be read.
- Review the HTML and JavaScript source (DevTools → Sources / View Source) for hidden links, comments, and hardcoded paths.
- Client-side checks like `isAdmin` are only UI logic. Real enforcement must happen server-side.
- If `robots.txt` yields nothing, move on to page source, JS files, and other disclosure points.

---

## 10. Tools Used

- Web browser (Chrome)
- Chrome DevTools (Sources tab)
- Manual enumeration (no automated tooling required)

---

*Writeup for educational purposes, completed on PortSwigger's intentionally vulnerable lab environment.*
