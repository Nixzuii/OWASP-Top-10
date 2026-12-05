# CTF Writeup: Unprotected Admin Functionality

| Title | Description |
| :--- | :--- |
| **Platform** | PortSwigger Web Security Academy |
| **Challenge** | Lab: Unprotected admin functionality |
| **Category** | Web Security → Access Control |
| **Difficulty** | Apprentice |
| **Vulnerability** | Broken Access Control (Vertical Privilege Escalation) |
| **Objective** | Delete the user `carlos` |
| **Status** | ✅ Solved |

---

## 1. Challenge Description

The lab exposes an admin panel with no access control protecting it. The goal is to locate the panel and use it to delete the user `carlos`.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/a808b515-c345-47cd-958e-5bd203985a2f" />

---

## 2. Reconnaissance

I launched the lab and browsed the target, an online shop ("We Like To Shop"). The homepage has no visible link to any admin functionality, so I turned to common discovery spots for hidden paths.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/a12c0a01-d47e-4ea4-911d-87538b36c28c" />

**Approach:** Check `/robots.txt`. It is often used to tell crawlers which paths to avoid, and can accidentally reveal sensitive locations.

---

## 3. Enumeration: `robots.txt`

Request:

```
GET /robots.txt
```

Response:

```
User-agent: *
Disallow: /administrator-panel
```

The file discloses the hidden admin path: **`/administrator-panel`**.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/e6a5f894-934e-4853-8244-550cd2c9f089" />

> 💡 `robots.txt` is a polite request to crawlers, **not** a security control. Listing a sensitive path here advertises it to attackers.

---

## 4. Exploitation

### 4.1 Accessing the admin panel

I navigated directly to the disclosed path:

```
https://<LAB-ID>.web-security-academy.net/administrator-panel
```

The panel loaded **without any authentication or authorization check**. I was not logged in as an administrator. It lists all users with a **Delete** link next to each:

- `wiener`
- `carlos`

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/cbfe8335-16db-403d-8aa3-0b05923063c7" />

### 4.2 Deleting the target user

I clicked **Delete** next to `carlos`. The application responded with **"User deleted successfully!"**, and `carlos` was removed from the user list.

---

## 5. Proof of Solve

The lab banner shows **"Congratulations, you solved the lab!"** and the status changed from *Not solved* to **Solved**.

<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/6a40dd23-ba5e-4dd3-a48f-580ca9002f1c" />

---

## 6. Attack Chain Summary

```
robots.txt  ──►  /administrator-panel  ──►  Delete "carlos"  ──►  Lab solved
(info leak)      (no access control)        (privileged action)
```

| Step | Action | Result |
|------|--------|--------|
| 1 | Browse the lab homepage | No admin link visible |
| 2 | Visit `/robots.txt` | Discovered `/administrator-panel` |
| 3 | Visit `/administrator-panel` | Admin panel accessible to unauthenticated user |
| 4 | Click **Delete** on `carlos` | User deleted, lab solved |

---

## 7. Root Cause

1. **Missing access control:** the `/administrator-panel` endpoint performs no authentication or role check, so any visitor can use admin functions.
2. **Security through obscurity:** the application relied on the path being hidden, then disclosed it in `robots.txt`.

---

## 8. Remediation

- **Enforce server-side authorization** on every admin endpoint. Verify the user is authenticated and holds an admin role before processing the request.
- **Deny by default.** Restrict access unless explicitly granted.
- **Don't rely on obscurity.** Hidden or unlinked URLs are not a security control.
- **Keep sensitive paths out of `robots.txt`.** Protect them with real access controls instead.
- **Apply authorization to actions as well as pages**, so the delete function itself checks permissions.

---

## 9. Key Takeaways

- Always check `robots.txt`, `sitemap.xml`, and similar files during recon.
- Test whether privileged pages enforce access control by visiting them directly.
- Unprotected functionality is the simplest form of vertical privilege escalation: no exploit is needed, only discovery.

---

## 10. Tools Used

- Web browser (Chrome)
- Manual enumeration (no automated tooling required)

---

*Writeup for educational purposes, completed on PortSwigger's intentionally vulnerable lab environment.*
