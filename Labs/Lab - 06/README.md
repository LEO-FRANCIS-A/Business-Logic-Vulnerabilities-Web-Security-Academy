# Lab 06: Weak isolation on dual-use endpoint

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/Difficulty-Apprentice-green?style=for-the-badge" alt="Difficulty">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge" alt="Status">
</p>

## 📌 1. Lab Overview

This lab demonstrates a business logic vulnerability caused by **weak isolation on a dual-use endpoint**.

The application provides a password-change functionality that allows authenticated users to update their passwords. However, the endpoint also accepts a `username` parameter to identify the account whose password should be changed.

The application relies on client-side validation to ensure that all required fields are submitted. However, these restrictions are not adequately enforced on the server side.

By intercepting and modifying the password-change request, it is possible to remove the `current-password` parameter and change the password of another user, including the administrator.

### 🎯 Objective

Gain access to the administrator account, access the administrative panel, and delete the user `carlos`.

### Initial Credentials

```text
Username: wiener
Password: peter
```

---

## 🔍 2. Initial Investigation

I started by logging into the application using the credentials provided by the lab:

```text
wiener:peter
```

After logging in, I navigated to the **My Account** page.

The page provided an option to change the account password. The password-change form contained the following input fields:

1. Username
2. Current password
3. New password
4. Confirm new password

![Password change functionality](screenshots/change_password.png)

Initially, the application appeared to enforce all four fields as mandatory. The browser would not allow the form to be submitted if any required field was left empty.

However, I wanted to investigate whether these restrictions were also enforced by the server.

---

## 🔬 3. Capturing the Normal Password Change Request

I entered the required information into the password-change form and intercepted the request using Burp Suite.

The normal request contained the following parameters:

```http
POST /my-account/change-password HTTP/2

csrf=<csrf-token>&username=wiener&current-password=1234&new-password-1=peter&new-password-2=peter
```

The parameters included:

| Parameter | Purpose |
|---|---|
| `csrf` | CSRF token |
| `username` | Identifies the account whose password is being changed |
| `current-password` | Existing password of the account |
| `new-password-1` | New password |
| `new-password-2` | Confirmation of the new password |

The request showed that the username was supplied as a parameter rather than being implicitly determined from the authenticated session.

This was an important observation because it suggested that the endpoint might be handling password changes for different usernames.

![Normal password change request](screenshots/normal_password_change.png)

---

## ⚠️ 4. Identifying the Client-Side Validation

The password-change form required all four input fields to be completed before submission.

However, client-side validation only controls what the browser allows users to submit through the interface.

It does not guarantee that the server independently checks whether every required parameter is present.

An attacker can intercept the request using Burp Suite and modify it before forwarding it to the server.

This led me to investigate what would happen if the `current-password` parameter was removed entirely.

---

## 💥 5. Exploiting the Vulnerability

I sent the intercepted password-change request to Burp Suite Repeater.

Since I knew the username of the administrator but did not know the administrator's current password, I modified the request.

The important changes were:

- Changed `username` from `wiener` to `administrator`.
- Removed the entire `current-password` parameter.
- Set both new-password parameters to the same value.
- Retained the CSRF token.

The modified request looked like this:

```http
POST /my-account/change-password HTTP/2

csrf=<csrf-token>&username=administrator&new-password-1=leo&new-password-2=leo
```

![Malicious password change request](screenshots/malicious_password_change.png)

Notice that the `current-password` parameter is completely absent from the modified request.

Although the browser would normally prevent submission without this field, sending the modified request directly through Burp Suite bypassed the browser's client-side validation.

More importantly, the server processed the request without requiring the administrator's existing password.

The response was successful, indicating that the password-change operation had been accepted.

This demonstrated that the endpoint did not adequately enforce the current-password requirement on the server side.

---

## 🔓 6. Accessing the Administrator Account

After successfully changing the administrator's password, I used the following credentials to log in:

```text
Username: administrator
Password: leo
```

I was able to authenticate successfully and access the administrator account.

![Administrator account access](screenshots/administrator_bypass.png)

This confirmed that the modified request had successfully changed the administrator's password without requiring knowledge of the original password.

---

## 🛠️ 7. Accessing the Administrative Panel

After gaining access to the administrator account, I navigated to the administrative panel.

The panel displayed the registered users and provided administrative functionality to delete user accounts.

![Administrative panel](screenshots/admin_panell.png)

Since the lab objective was to delete `carlos`, I located the corresponding account and used the available deletion functionality.

---

## ✅ 8. Lab Completion

After deleting the user `carlos`, the application confirmed that the user had been deleted successfully.

The lab displayed the completion message:

```text
Congratulations, you solved the lab!
```

![Lab successfully completed](screenshots/lab_donee.png)

**Lab Status: Solved**

---

## 🧠 9. Root Cause Analysis

The root cause of this vulnerability was the application's failure to enforce mandatory input requirements consistently on the server side.

The password-change functionality relied on client-side validation to ensure that the current password was supplied.

However, an attacker could bypass this restriction by intercepting the HTTP request and removing the `current-password` parameter.

The endpoint also accepted a username parameter, allowing the request to target an account other than the currently authenticated user.

The server failed to ensure that the requested password change was authorized for the specified account when the current-password parameter was absent.

Consequently, an authenticated normal user could change another user's password, including the administrator's password.

### Vulnerability Flow

```text
Login as Normal User
        |
        v
Navigate to My Account
        |
        v
Open Change Password Functionality
        |
        v
Capture Normal Request in Burp Suite
        |
        v
Modify the Request
        |
        +---- Change username to administrator
        |
        +---- Remove current-password parameter
        |
        +---- Set new password parameters
        |
        v
Forward Modified Request
        |
        v
Server Accepts Password Change
        |
        v
Login as Administrator
        |
        v
Access Admin Panel
        |
        v
Delete User carlos
```

---

## ⚠️ 10. Security Impact

This vulnerability can have serious security consequences because it allows an authenticated user to modify another user's credentials without knowing their existing password.

Potential impacts include:

- **Account takeover:** An attacker can change another user's password and subsequently authenticate as that user.
- **Privilege escalation:** A normal user can gain access to an administrator account.
- **Unauthorized administrative access:** Attackers can access functionality intended exclusively for privileged users.
- **Account compromise:** Other users' accounts may become inaccessible after their passwords are changed.
- **Unauthorized actions:** Once an administrator account is compromised, an attacker may perform administrative operations such as deleting users or modifying application data.

---

## 🛡️ 11. Mitigation

To prevent this vulnerability, applications should:

1. **Enforce server-side validation:** Never rely exclusively on browser-side validation for mandatory parameters.
2. **Require current-password verification:** Password changes should require verification of the existing password where appropriate.
3. **Bind operations to the authenticated user:** A normal user should not be able to change another user's password simply by modifying a username parameter.
4. **Implement proper authorization checks:** Verify that the authenticated user is authorized to perform the requested password-change operation on the target account.
5. **Separate administrative functionality:** Administrative password-reset operations should use a dedicated, properly authorized workflow rather than relying on the same weakly isolated endpoint.
6. **Handle missing parameters securely:** Requests containing missing or invalid mandatory parameters should be rejected by the server.

---

## 💡 12. Key Learnings

- Client-side validation is not a security boundary.
- Mandatory input fields must be validated independently on the server.
- Removing a parameter entirely can expose unexpected server-side execution paths.
- A dual-use endpoint must correctly distinguish between operations performed by normal users and privileged users.
- User-controlled parameters such as `username` should never be trusted as proof of authorization.
- Password-change functionality deserves particular attention because weaknesses can directly lead to account takeover and privilege escalation.

### Final Takeaway

The key lesson from this lab is that **the presence of mandatory fields in a browser form does not guarantee that the server enforces those requirements**.

As a penetration tester, I should inspect the underlying HTTP requests rather than relying only on the application's interface.

Removing individual parameters, testing alternative request structures, and examining how the server processes those requests can expose unexpected execution paths and serious authorization weaknesses.

---

<p align="center">
  <b>Lab completed successfully — PortSwigger Web Security Academy</b>
</p>
