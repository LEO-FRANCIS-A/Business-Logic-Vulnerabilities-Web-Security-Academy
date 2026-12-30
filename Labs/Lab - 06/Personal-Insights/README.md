# Lab 06: 

> [!NOTE]
> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Apprentice
> - **Status:** Solved
> - **Tools:** Burp Suite, Burp Repeater

## 1. Lab Objective

The objective of this lab was to access the administrator account and delete the user `carlos`.

The lab provided the following credentials:

```text
Username: wiener
Password: peter
```

I initially logged in using these credentials to understand the application's normal workflow and explore its available functionalities.

## 2. Initial Investigation

After logging in, I navigated to the **My Account** page.

I noticed that the application provided a password-change functionality.

The password-change form contained four inputs:

1. Username
2. Current password
3. New password
4. Confirm new password

Initially, I tried to understand how the password-changing process worked.

I assumed that all four inputs were mandatory because the application required them to be filled in before submitting the form.

However, I started thinking about something:

**What if these restrictions were only enforced on the client side and not on the server side?**

In other words, the browser might require all four inputs, but what if the server didn't independently validate whether all those parameters were present?

I decided to investigate this using Burp Suite.

## 3. Capturing the Normal Password Change Request

I entered the required information into the password-change form and intercepted the request using Burp Suite.

The normal request contained the following parameters:

```http
POST /my-account/change-password HTTP/2
```

The request body was:

```text
csrf=<csrf-token>&username=wiener&current-password=1234&new-password-1=peter&new-password-2=peter
```

After inspecting the request, I understood the purpose of each parameter.

|Parameter|Purpose|
|---|---|
|`csrf`|CSRF token|
|`username`|Identifies the account whose password is being changed|
|`current-password`|Existing password|
|`new-password-1`|New password|
|`new-password-2`|Confirmation of the new password|

One thing that caught my attention was the `username` parameter.

The request explicitly supplied the username of the account whose password was being changed.

I started wondering whether I could modify this parameter to target another account.

But there was another problem.

I didn't know the administrator's current password.

This brought me back to my initial assumption about the mandatory fields.

## 4. Identifying the Client-Side Restriction

Since the browser required all four inputs, I wanted to check whether the server actually enforced the same requirement.

My approach was simple:

Instead of submitting the request normally through the browser, I would intercept it and modify its parameters using Burp Suite Repeater.

I specifically wanted to investigate what would happen if I completely removed the `current-password` parameter.

Why this parameter?

Because the only thing preventing me from changing the administrator's password was the fact that I didn't know the administrator's existing password.

If the server accepted the request without that parameter, I might be able to change the password without knowing the original one.

## 5. Exploiting the Vulnerability

I sent the intercepted request to Burp Suite Repeater.

Then I modified the request.

My changes were:

1. Changed the `username` parameter from `wiener` to `administrator`.
2. Completely removed the `current-password` parameter.
3. Changed both new-password parameters to `leo`.
4. Retained the CSRF token.

The modified request body looked like this:

```text
csrf=<csrf-token>&username=administrator&new-password-1=leo&new-password-2=leo
```

Notice that the `current-password` parameter was completely removed.

I forwarded the modified request to the server.

Interestingly, the server accepted the request and returned an HTTP `200 OK` response.

This was the important discovery.

Even though the browser required the current password, the server didn't enforce that requirement when processing my modified request.

I had successfully changed the administrator's password without knowing the original password.

## 6. Accessing the Administrator Account

After the password change was accepted, I attempted to log in using the administrator's credentials.

I used:

```text
Username: administrator
Password: leo
```

I successfully authenticated and gained access to the administrator account.

This confirmed that the password modification had actually worked.

## 7. Accessing the Administrative Panel

After logging in as the administrator, I navigated to the administrative panel.

The panel displayed the registered users and provided the functionality to delete user accounts.

I located the user `carlos` and used the Delete functionality.

## 8. Lab Completion

After deleting the user, the application displayed the following confirmation:

```text
User deleted successfully!
```

The user `carlos` was successfully removed, and the lab displayed the completion message.

**Lab Status: Solved.**

## 9. What Actually Went Wrong?

The main issue was the difference between client-side validation and server-side validation.

Initially, the application appeared to enforce all four password-change inputs.

However, those restrictions were not adequately enforced by the server.

When I removed the `current-password` parameter from the HTTP request, the server still processed the password-change operation.

There was another important issue with the endpoint.

It accepted a `username` parameter that identified the account being modified.

The application failed to properly authorize the password change for the specified account when the current-password parameter was absent.

This allowed me to change another user's password, including the administrator's password.

### Vulnerability Flow

```text
Login as Normal User (wiener)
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
Send Request to Repeater
            |
            v
Modify Username to administrator
            |
            v
Remove current-password Parameter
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
Access Administrative Panel
            |
            v
Delete User carlos
            |
            v
Lab Solved
```

## 10. Security Impact

In a real-world application, this type of vulnerability could lead to:

- **Account Takeover:** An attacker could change another user's password without knowing their existing password.
- **Privilege Escalation:** A normal user could gain access to an administrator account.
- **Unauthorized Password Changes:** Attackers could modify credentials belonging to other users.
- **Administrative Compromise:** Once the administrator account is compromised, attackers could perform privileged operations.
- **Loss of Account Availability:** Legitimate users could lose access to their accounts after unauthorized password changes.

## 11. Mitigation

To prevent this vulnerability:

1. **Enforce Server-Side Validation:** Mandatory parameters must be validated independently by the server.
2. **Verify Current Passwords:** Password changes should require verification of the existing password where appropriate.
3. **Implement Proper Authorization:** An authenticated user must not be able to change another user's password simply by modifying a username parameter.
4. **Bind Operations to the Authenticated Session:** Normal password-change functionality should operate on the authenticated user's account rather than trusting a client-supplied username.
5. **Handle Missing Parameters Securely:** The server should reject requests that omit mandatory security-sensitive parameters.
6. **Separate Administrative Password Resets:** Administrative password-reset operations should use a dedicated, properly authorized workflow.

## 12. My Key Learnings

This lab taught me to question the restrictions that I see in an application's user interface.

Initially, I assumed that all four password-change inputs were mandatory because the browser required them.

But I started thinking about whether the server actually enforced those restrictions.

That assumption led me to inspect the HTTP request and experiment with removing individual parameters.

The interesting part was that I didn't need to discover the administrator's current password.

I simply removed the `current-password` parameter and changed the username to `administrator`.

The server accepted the request, and I was able to take over the administrator account.

A few important things I learned:

- Client-side validation is not a security boundary.
- A parameter that is mandatory in the browser might not be mandatory on the server.
- Removing an entire parameter can expose unexpected server-side behaviour.
- I should inspect how the server handles modified HTTP requests instead of relying only on the application's interface.
- Endpoints that accept user identifiers need proper authorization checks.
- Password-change functionality deserves particular attention because weaknesses can directly lead to account takeover.

### Final Takeaway

**Never assume that a restriction enforced by the browser is also enforced by the server.**

This was the main lesson I learned from this lab.

As a penetration tester, I should always inspect the underlying HTTP requests and test how the server behaves when mandatory parameters are modified or completely removed.

Sometimes, the interesting vulnerability isn't in what the application allows us to submit through its interface, but in what the server accepts when we bypass that interface.

#PortSwigger #BusinessLogicVulnerabilities #WeakIsolation #AccessControl #PrivilegeEscalation
