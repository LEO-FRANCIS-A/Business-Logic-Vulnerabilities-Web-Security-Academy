## Lab 05: Inconsistent security controls

> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Apprentice
> - **Status:** Solved
> - **Tools:** Burp Suite, Browser

## 1. What I Was Trying to Achieve

The objective of this lab was to access the administrative panel and delete the user `carlos`.

The application restricted administrative access to users whose email addresses belonged to the company's domain:

```text
@dontwannacry.com
```

Initially, I didn't have an account associated with this domain.

The application also required email verification during registration, which meant I couldn't simply register using an email address that I didn't own.

My objective was to understand how the application handled email addresses and find a way to obtain administrative access.

## 2. My Initial Approach

As usual, I started by registering a normal account using the email address provided by the lab.

I completed the email verification process using the application's email client.

I wanted to understand the normal workflow of the application before looking for any business logic flaws.

After logging in, I explored the available functionalities and attempted to access the administrative panel.

However, the application displayed the following message:

```text
Admin interface only available if logged in as a DontWannaCry user
```

This indicated that administrative access was restricted based on the user's email domain.

I understood that I needed an account with an email address ending in:

```text
@dontwannacry.com
```

However, I couldn't register directly using this domain because I didn't have access to its email inbox to complete the verification process.

## 3. Discovering the Email Update Functionality

While exploring my account, I noticed something interesting.

There was an option to update my registered email address.

This caught my attention because the application already had an email verification mechanism during registration.

I wanted to understand whether the same verification requirement was enforced when updating an existing email address.

Initially, my assumption was that the application would send another confirmation email whenever I changed my registered email address.

I thought about using an email address that would satisfy both conditions:

- It should end with `@dontwannacry.com`.
- The verification email should reach my accessible inbox.

However, I decided to investigate the email update functionality first.

## 4. Identifying the Business Logic Flaw

This was where I discovered the actual vulnerability.

The application required email verification during registration, but the email update functionality didn't enforce the same restriction.

In other words, I could change my registered email address without verifying ownership of the new address.

This was something I initially didn't expect.

I thought that email verification would be required throughout the account management workflow.

But the application handled these two functionalities differently.

### Comparing the Security Controls

| Functionality | Email Verification |
|---|---|
| Initial registration | Required |
| Updating registered email | Not required |

This inconsistency was the actual business logic vulnerability.

The application trusted the email address provided through the update functionality without requiring proof that I owned the new address.

## 5. Exploiting the Vulnerability

Once I understood the issue, the exploitation was straightforward.

I didn't need to register another account or find a way to receive verification emails at the company's domain.

I simply used the existing email update functionality.

I changed my registered email address to:

```text
leo@dontwannacry.com
```

The application accepted the new email address without requiring any additional verification.

I then checked my account to confirm that the email address had been updated.

This was the important moment.

I had successfully changed my account's email address to the trusted company domain without proving ownership of that email address.

## 6. Accessing the Administrative Panel

After updating my email address, I attempted to access the administrative panel again.

This time, the application allowed me to access it.

The administrative panel displayed the list of registered users.

Among the users, I could identify:

- `wiener`
- `carlos`
- `leo`

This confirmed that the application was now recognizing my account as a DontWannaCry user.

## 7. Completing the Lab

The objective was to delete the user:

```text
carlos
```

I located the user in the administrative panel and clicked the Delete functionality.

The application returned:

```text
User deleted successfully!
```

The user was successfully deleted, and the lab displayed the completion message.

**Lab Status: Solved.**

## 8. What I Initially Thought vs What Actually Happened

One interesting part of this lab was that my initial assumption was different from the actual vulnerability.

Initially, I thought I needed to manipulate the email address so that:

1. The application would recognize it as a `@dontwannacry.com` address.
2. The verification email would still be delivered to my accessible inbox.

I was thinking about how to satisfy both requirements simultaneously.

However, the application had a much bigger flaw.

It didn't require email verification when updating the registered email address.

I didn't need to manipulate the email delivery mechanism at all.

I simply changed my email address and accessed the administrative panel.

This was an important observation because I initially focused on solving the email verification problem without realizing that the update functionality itself was vulnerable.

## 9. Root Cause Analysis

The root cause was inconsistent enforcement of email verification across different application functionalities.

During registration, the application required users to verify ownership of their email addresses.

However, when an existing user updated their email address, the application accepted the new value without requiring verification.

The administrative authorization mechanism relied on the email domain associated with the account.

Since the email update functionality allowed an unverified email address to be stored, a normal user could change their account information to satisfy the administrative access requirement.

The problem wasn't simply that users could update their email addresses.

The actual problem was that the application failed to enforce the same security requirement when modifying a security-sensitive account attribute.

### Vulnerability Flow

```text
Register a Normal Account
          |
          v
Verify Email Address
          |
          v
Log in to the Application
          |
          v
Attempt to Access Admin Panel
          |
          v
Access Denied
          |
          v
Discover Email Update Functionality
          |
          v
Change Email to @dontwannacry.com
          |
          v
No Verification Required
          |
          v
Access Administrative Panel
          |
          v
Delete User carlos
          |
          v
Lab Solved
```

## 10. Security Impact

If this vulnerability existed in a real-world application, an attacker could potentially:

- **Privilege Escalation:** Obtain administrative privileges by modifying an account attribute.
- **Authorization Bypass:** Circumvent domain-based administrative restrictions.
- **Account Manipulation:** Change security-sensitive account information without proper verification.
- **Unauthorized Administrative Operations:** Access functionality intended for trusted users.
- **Identity Validation Issues:** Make an account appear to belong to an organization without proving ownership of its email domain.

The actual impact depends on how the application uses email addresses in its authorization mechanism.

## 11. Mitigation

Some important security measures to prevent this vulnerability:

1. **Verify Updated Email Addresses:** Require users to confirm ownership of a new email address before treating it as verified.
2. **Apply Consistent Security Controls:** Enforce equivalent security requirements during registration and account updates.
3. **Separate Email Verification from Email Values:** Maintain an explicit server-side verification status instead of assuming an email address is trusted simply because it belongs to a particular domain.
4. **Enforce Server-Side Authorization:** Administrative access should depend on securely established authorization attributes rather than editable profile information.
5. **Revalidate Security-Sensitive Changes:** Any modification that can influence access privileges should trigger appropriate validation and authorization checks.

## 12. My Key Takeaway

This lab taught me to look beyond the initial registration process when investigating business logic vulnerabilities.

Initially, I thought the main challenge was finding a way to register using the company's email domain while still receiving the verification email.

But after exploring the account functionality, I discovered that the application didn't enforce email verification when updating an existing email address.

That completely changed my approach.

I didn't need to manipulate the email verification process. I just needed to identify the inconsistency between registration and email updating.

**The biggest lesson from this lab is that security controls must remain consistent throughout an application's entire workflow.**

Just because an application validates user information during registration doesn't mean that the same information is protected when it is modified later.

As a penetration tester, I should investigate not only how an application creates user accounts but also how it handles changes to existing account information.

---

## Related Topics

- [[Business Logic Vulnerabilities]]
- [[Authentication and Authorization]]
- [[Access Control]]
- [[Privilege Escalation]]
- [[Input Validation]]
- [[Account Management]]
- [[Email Verification]]

#PortSwigger #BusinessLogicVulnerabilities #InconsistentSecurityControls #AccessControl #PrivilegeEscalation
