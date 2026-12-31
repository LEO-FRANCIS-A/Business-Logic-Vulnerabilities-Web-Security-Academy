# Lab - 08

## Lab Status

- **Platform:** PortSwigger Web Security Academy
- **Topic:** Business Logic Vulnerabilities
- **Difficulty:** Practitioner
- **Status:** Solved
- **Tools:** Burp Suite, Burp Proxy

## 1. Lab Objective

The objective of this lab was to exploit a weakness in the application's authentication workflow, access the administrative panel, and delete the user `carlos`.

The lab provided the following credentials:

```text
Username: wiener
Password: peter
```

## 2. My Approach

I started by logging into the application using the credentials provided by the lab.

After submitting the credentials, I noticed that the application did not directly redirect me to the authenticated interface.

Instead, it displayed a page called **Role Selector**, where I had to choose a role before proceeding.

The available roles were:

- User
- Content Author

There was no administrator option.

This made me curious about how the application was handling role assignment during the authentication process.

### Understanding the Workflow

I opened Burp Suite and started observing the requests generated during login.

I noticed that authentication involved multiple requests.

The workflow looked like this:

```text
POST /login
     |
     v
GET /role-selector
     |
     v
POST /role-selector
     |
     v
Authenticated Interface
```

So, the application was not simply validating the username and password. It also required another step where the user had to select a role.

I wanted to understand whether the application was actually enforcing this sequence on the server side.

### My Initial Attempts

Initially, I thought the vulnerability might be related to manipulating the role parameter.

Since the role selector only provided two options, I wanted to check whether I could modify the value directly using Burp Suite Repeater.

I tried changing the user parameter to:

```http
user=admin
```

I also tried:

```http
user=administrator
```

But neither attempt worked.

The application did not grant me administrator privileges through these modifications.

So, instead of continuing to manipulate the role value, I changed my approach.

### What If I Skip the Role Selection?

I went back to the authentication workflow and looked at the sequence of requests again.

```text
POST /login
     |
     v
GET /role-selector
     |
     v
POST /role-selector
     |
     v
Authenticated Interface
```

I started thinking:

**What happens if I don't even visit the role-selection page?**

The application expected me to complete this stage before proceeding. But was that requirement actually being checked by the server?

I wanted to test what would happen if I interrupted the workflow before reaching the role-selection page.

### Exploiting the Workflow

To test this, I enabled Intercept in Burp Suite and logged in again using:

```text
wiener:peter
```

After submitting the credentials, Burp Suite intercepted the login request.

I forwarded the request and continued forwarding the subsequent requests until I reached:

```http
GET /role-selector HTTP/2
```

This was the important request.

Instead of forwarding it, I decided to **drop the request**.

I wanted to see how the application would behave if the role-selection stage was never loaded.

So, I dropped the request and reloaded the application's homepage.

Interestingly, the application allowed me to access the administrative interface.

This was the breakthrough.

I had not completed the expected role-selection process, but the application still allowed me to proceed to the administrative functionality.

### Accessing the Admin Panel

After reaching the administrative interface, I navigated to the user-management section.

The interface displayed the registered users, including:

```text
wiener
carlos
```

Since the objective was to delete `carlos`, I used the available administrative functionality to delete the account.

The application confirmed that the user had been deleted successfully.

```text
User deleted successfully!
```

**THE LAB WAS SOLVED**

## 3. Understanding the Vulnerability

The interesting part of this lab was that my initial approach was focused on manipulating the role parameter.

But that was not what worked.

The actual weakness I exploited was in the way the application handled the authentication workflow.

The application expected the user to follow a particular sequence:

```text
Login
  |
  v
Credentials Validated
  |
  v
Role Selection
  |
  v
Authenticated Interface
```

However, when I dropped the request responsible for loading the role-selection page, the application still allowed me to access administrative functionality.

This suggests that the application was not correctly enforcing the expected authentication state before granting access.

In other words, the application appeared to rely on the expected request sequence rather than independently verifying that the required authentication stages had been completed.

### My Initial Approach vs. What Worked

| Initial Approach | What Worked |
|---|---|
| Manipulate the role parameter | Interrupt the authentication workflow |
| Try `user=admin` | Drop the `GET /role-selector` request |
| Try `user=administrator` | Reload the application homepage |
| Expect the application to accept an administrator role | Observe the unexpected administrative access |

The important difference was that I stopped focusing on the role value and started investigating the workflow itself.

## 4. Root Cause

The underlying issue was insufficient enforcement of the application's authentication state transitions.

The application implemented authentication as a multi-stage process, but it did not correctly handle the situation where an intermediate stage was skipped.

A secure implementation should maintain explicit server-side authentication states.

For example:

```text
Unauthenticated
      |
      v
Credentials Validated
      |
      v
Role Selection Pending
      |
      v
Role Selection Completed
      |
      v
Fully Authenticated
      |
      v
Authorization Checks
      |
      v
Access Granted
```

If the role-selection stage is skipped, the application should not treat the session as fully authenticated.

Every protected endpoint should independently verify the user's authentication state and permissions before allowing access.

## 5. Security Impact

Depending on how the application handles authentication and authorization, this type of workflow weakness can lead to:

- **Authentication Bypass:** An attacker may access protected functionality without completing the required authentication stages.
- **Privilege Escalation:** An attacker may obtain privileges that should not be available to their account.
- **Unauthorized Administrative Access:** Administrative functionality may become accessible through an unexpected authentication state.
- **Unauthorized Account Management:** An attacker may gain the ability to modify or delete other users' accounts.

In this lab, I was able to access the administrative interface and delete the user `carlos`.

## 6. Mitigation

To prevent this type of vulnerability:

1. **Enforce Server-Side State Transitions:** The server must validate every mandatory stage of the authentication workflow.
2. **Validate Authentication Completion:** Protected endpoints should verify that all required authentication stages have been completed.
3. **Maintain Explicit Session States:** Keep track of whether a user is unauthenticated, has validated credentials, is waiting for role selection, or is fully authenticated.
4. **Reject Unexpected Transitions:** Requests that skip mandatory stages should not be accepted.
5. **Separate Authentication and Authorization:** Validating credentials should not automatically grant administrative privileges.
6. **Apply Independent Authorization Checks:** Administrative endpoints must verify the user's actual permissions on every request.

## 7. My Key Learnings

This lab taught me to look beyond individual parameters and investigate how the entire application workflow behaves.

Initially, I tried manipulating the role parameter because I thought the vulnerability might be related to role assignment.

But those attempts failed.

Instead of continuing with the same approach, I went back and examined the sequence of authentication requests.

That led me to another question:

**What happens if an expected authentication step never occurs?**

By dropping the role-selection request, I was able to identify the weakness in the application's workflow.

A few things I learned from this lab:

- Authentication is not just about validating a username and password. The application must also manage the authentication state correctly.
- Applications should not assume that users will always follow the intended sequence of requests.
- Burp Suite Intercept allows me to forward, modify, and drop requests to investigate unexpected application behaviour.
- Skipping an intermediate request can reveal weaknesses in multi-stage workflows.
- Authentication and authorization are separate security mechanisms.
- A failed parameter-manipulation attempt does not mean the functionality is secure. Sometimes the weakness exists in the workflow itself.

### Final Takeaway

The important thing I learned from this lab was to question whether the application actually enforces every step of its expected workflow.

Instead of only testing whether I could manipulate the role assigned to an account, I investigated what would happen if I skipped the stage responsible for role selection.

As a penetration tester, I should investigate what happens when requests are skipped, interrupted, repeated, or accessed in an unexpected order.

Sometimes, the vulnerability is not in an individual parameter or request. It exists in how the application handles the transitions between different stages of a workflow.

**THE LAB WAS SOLVED**
