# Lab 05: Inconsistent security controls

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/Difficulty-Apprentice-green?style=for-the-badge" alt="Difficulty">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge" alt="Status">
</p>

## 📌 1. Lab Overview

This lab demonstrates an **inconsistent security controls** vulnerability in which the application applies different security requirements to different functionalities.

The application restricts access to its administrative interface to users whose email address belongs to the company's domain:

```text
@dontwannacry.com
```

During registration, the application requires users to verify their email address. However, the email update functionality does not enforce the same verification requirement.

By exploiting this inconsistency, a normal user can change their registered email address to one ending in `@dontwannacry.com` without completing email verification. This allows the user to satisfy the application's administrative access condition.

### 🎯 Objective

Access the administrative panel and delete the user `carlos`.

---

## 🔍 2. Initial Investigation

After opening the lab, I explored the application's available functionality.

When I attempted to access the administrative panel as a normal user, the application displayed the following message:

```text
Admin interface only available if logged in as a DontWannaCry user
```

This indicated that administrative access was restricted based on the user's email domain.

![Admin access restriction](screenshots/admin_access.png)

The application provided an email client and an initial email address for registration. Since the registration process required email verification, I initially registered using the email address provided by the lab.

The verification process ensured that the user could access the registered email inbox and confirm ownership of the address.

At this point, I understood that simply registering an account was not sufficient to access the administrative functionality.

---

## 🔎 3. Identifying the Inconsistent Security Control

While exploring the account functionality, I noticed that the application provided an **Update email** feature.

![Email update functionality](screenshots/update_email_parameter.png)

This was an important observation because the application enforced email verification during registration, but the email update functionality appeared to work differently.

I investigated whether changing the email address through this functionality required another verification step.

The following screenshot shows the account's email update interface.

![Email update interface](screenshots/admin.png)

I then attempted to modify my email address so that it would end with the trusted company domain:

```text
@dontwannacry.com
```

![Changing the registered email](screenshots/changing_mail.png)

---

## ⚙️ 4. Exploiting the Vulnerability

The key difference between the two functionalities was:

| Functionality | Security control |
|---|---|
| User registration | Requires email verification |
| Email update | Updates the email address without requiring verification |

The application trusted the email address supplied through the update functionality without applying the same verification process used during registration.

As a result, I was able to change my registered email address to an address ending in:

```text
@dontwannacry.com
```

The application updated my email address directly, without requiring me to verify ownership of the new address.

This created an inconsistency in the application's security controls.

Instead of proving that I actually owned a company email address, I only needed to modify the email value associated with my account.

---

## 🔓 5. Accessing the Administrative Panel

After successfully changing my email address, I attempted to access the administrative panel again.

This time, the application allowed me to access it.

![Administrative panel accessible](screenshots/admin_was_accessable.png)

The administrative panel displayed the list of registered users, including:

- `wiener`
- `carlos`
- `leo`

Since the lab objective was to delete `carlos`, I used the available administrative functionality to delete that account.

---

## ✅ 6. Lab Completion

After deleting `carlos`, the application displayed the following confirmation:

```text
User deleted successfully!
```

The user was no longer present in the administrative user list, and the lab displayed the successful completion message.

![Lab successfully completed](screenshots/lab_done.png)

**Lab Status: Solved**

---

## 🧠 7. Root Cause Analysis

The root cause was the **inconsistent enforcement of email verification requirements** across different application functionalities.

During registration, the application required users to verify their email addresses. However, when an existing user updated their email address, the application accepted the new value without requiring verification.

The application's administrative access control relied on the email domain associated with the account. Because the email update functionality allowed an unverified address to be stored, a normal user could make their account appear to belong to the trusted company domain.

The underlying problem was not simply the ability to update an email address. It was the failure to enforce the same security requirement when that security-sensitive attribute was modified.

### Vulnerability Flow

```text
Normal User Registration
          |
          v
Email Verification Required
          |
          v
User Account Created
          |
          v
Access to Admin Panel Denied
          |
          v
User Updates Registered Email
          |
          v
No Email Verification Required
          |
          v
Email Changed to @dontwannacry.com
          |
          v
Administrative Access Granted
          |
          v
Delete User carlos
```

---

## ⚠️ 8. Security Impact

This vulnerability allows an unprivileged user to bypass an administrative access restriction by manipulating an account attribute.

Potential impacts include:

- **Privilege escalation:** A normal user can obtain access to functionality intended for privileged users.
- **Unauthorized administrative access:** Users can access administrative interfaces without satisfying the intended trust requirements.
- **Account manipulation:** An attacker may perform administrative actions, including deleting other users.
- **Broken access control:** Authorization decisions become unreliable when they depend on user-controlled attributes that are not properly validated.

The actual impact depends on the administrative functionality exposed by the application.

---

## 🛡️ 9. Mitigation

To prevent this type of vulnerability:

1. **Verify updated email addresses:** Require users to confirm ownership of a new email address before treating it as verified.
2. **Apply consistent security controls:** Enforce the same business and security requirements across registration, profile updates, and other account-management functionality.
3. **Separate verification status from email values:** Maintain an explicit server-side verification status instead of assuming that an email address is trusted simply because it belongs to a particular domain.
4. **Enforce authorization server-side:** Administrative access should depend on a securely established authorization attribute, not merely an editable profile field.
5. **Revalidate security-sensitive changes:** Any modification that can influence access privileges should trigger appropriate validation and authorization checks.

---

## 💡 10. Key Learnings

- Security controls must be applied consistently across all application functionalities.
- A validation requirement enforced during registration should not be silently bypassed through profile-management functionality.
- Email addresses and other user-controlled attributes should not automatically be treated as trusted authorization information.
- Features such as email updates, password changes, and profile modifications deserve the same security scrutiny as registration.
- When testing an application, compare how different endpoints handle the same security-sensitive data.

### Final Takeaway

The important lesson from this lab is that **enforcing a security control at one stage of an application's workflow is not enough**.

An application may correctly validate a user's information during registration but still become vulnerable if the same information can be modified later without equivalent validation.

As a penetration tester, I should examine the entire lifecycle of security-sensitive attributes and verify that the application's security requirements remain enforced whenever those attributes are created or changed.

---

<p align="center">
  <b>Lab completed successfully — PortSwigger Web Security Academy</b>
</p>
