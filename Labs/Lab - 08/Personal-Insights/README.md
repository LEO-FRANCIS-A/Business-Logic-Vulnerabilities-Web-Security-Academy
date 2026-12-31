# Lab - 08

## Lab Status

- **Platform:** PortSwigger Web Security Academy
- **Topic:** Business Logic Vulnerabilities
- **Difficulty:** Practitioner
- **Status:** Solved
- **Tools:** Burp Suite, Burp Proxy

## 1. Lab Objective

The objective of this lab was to exploit a weakness in the application's authentication workflow, access the administrator account, and delete the user `carlos`.

The lab provided the following credentials:

```
Username: wiener
Password: peter
```

My initial approach was to understand how the application handled authentication and how it assigned roles to authenticated users.

## 2. Initial Investigation

I started by logging into the application using the credentials provided by the lab.

After submitting the username and password, I noticed something interesting.

Instead of directly redirecting me to the authenticated application interface, the application displayed another page called **Role Selector**.

This page required me to select a role before proceeding.

The available roles were:

- User
- Content Author

There was no administrator option available.

This made me curious about how the application handled role assignment during authentication.

## 3. Understanding the Authentication Workflow

I started investigating the HTTP requests using Burp Suite.

After submitting my credentials, I observed that authentication involved multiple requests rather than a single login operation.

The workflow looked something like this:

```
1. POST /login
       |
       v
2. GET /role-selector
       |
       v
3. POST /role-selector
       |
       v
4. Access Authenticated Interface
```

The requests had the following responsibilities:

| Request          | Method | Purpose                      |
| ---------------- | ------ | ---------------------------- |
| `/login`         | POST   | Submit login credentials     |
| `/role-selector` | GET    | Load the role-selection page |
| `/role-selector` | POST   | Submit the selected role     |

After submitting my credentials, I forwarded the login request through Burp Suite.

The application then generated the request to retrieve the role-selection page.

At this point, I understood that the application had an additional authentication stage before allowing me to proceed.

## 4. My Initial Attempts

Initially, I thought the vulnerability might be related to manipulating the role parameter.

Since the role-selection page only provided two options, User and Content Author, I wanted to check whether I could directly modify the role value through Burp Suite Repeater.

I tried changing the user parameter to values such as:

```
user=admin
```

and:

```
user=administrator
```

However, neither attempt worked.

The application did not grant me administrator privileges through these modifications.

This made me think that the application was validating the role selection rather than blindly accepting arbitrary values supplied by the client.

At this point, I changed my approach.

Instead of continuing to manipulate the role parameter, I started thinking about the authentication workflow itself.

## 5. The Important Question: What If I Skip Role Selection?

After understanding the sequence of authentication requests, I noticed something worth investigating.

The application followed this sequence:

```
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

The application required me to select a role before proceeding, but I wanted to understand whether this requirement was actually enforced by the server.

My assumption was that the application might have a flawed authentication state machine.

Perhaps it was not correctly validating the authentication state when the role-selection stage was interrupted.

This led me to investigate what would happen if I deliberately skipped that stage.

## 6. Exploiting the Flawed State Machine

To test my assumption, I used Burp Suite Proxy with interception enabled.

### Step 1: Enable Intercept

I enabled the Intercept option in Burp Suite.

Then I returned to the login page and submitted the credentials:

```
wiener:peter
```

### Step 2: Forward the Login Requests

After submitting the credentials, Burp Suite intercepted the POST request to `/login`.

I forwarded the request.

After forwarding it, I received the subsequent request associated with the role-selection stage.

I forwarded the initial requests until Burp Suite intercepted:

```
GET /role-selector HTTP/2
```

### Step 3: Drop the Role-Selection Request

This was the important part.

Instead of forwarding the GET request to `/role-selector`, I decided to drop it.

I wanted to see how the application would behave if the role-selection page was never loaded.

My main question was:

**Where would the application lead me if I interrupted the role-selection stage?**

Would it deny access because I had not selected a role, or would it transition into some unexpected authentication state?

### Step 4: Reload the Application

After dropping the role-selection request, I reloaded the application's homepage.

Interestingly, the application allowed me to access the administrative interface.

I had successfully bypassed the expected role-selection stage.

This was the breakthrough.

Instead of requiring me to complete the entire authentication workflow, the application allowed access after the intermediate request was dropped.

## 7. Accessing the Administrative Panel

After bypassing the role-selection stage, I accessed the administrative panel.

I then navigated to the user-management section.

The administrative interface displayed the registered users, including the target account:

```
wiener
carlos
```

Since the objective was to delete `carlos`, I used the available administrative functionality to delete the account.

## 8. Lab Completion

After deleting the user `carlos`, the application displayed the following confirmation:

```
User deleted successfully!
```

The target account was no longer present in the user list, and PortSwigger displayed the successful lab completion message.

> [!SUCCESS] Lab Solved
>
> Successfully bypassed the role-selection stage and accessed administrative functionality to delete `carlos`.

## 9. What I Understood About the Vulnerability

The interesting part of this lab was that the vulnerability was not necessarily in the role parameter itself.

My initial attempts to manipulate the role parameter failed.

The actual weakness was in how the application managed its authentication states.

The application expected users to follow a particular sequence:

```
Login
  |
  v
Credentials Validated
  |
  v
Role Selection
  |
  v
Authenticated Session
```

However, when I dropped the role-selection request, the application did not handle the interrupted workflow correctly.

It allowed me to access the administrative interface without completing the expected role-selection stage.

This indicates that the application did not properly enforce the required state transitions before granting access to protected functionality.

### My Initial Assumption vs. What Actually Worked

| My Initial Approach                                    | What Actually Worked                         |
| ------------------------------------------------------ | -------------------------------------------- |
| Manipulate the role parameter                          | Interrupt the authentication workflow        |
| Try `user=admin`                                       | Drop the GET `/role-selector` request        |
| Try `user=administrator`                               | Reload the application homepage              |
| Expect the application to accept an administrator role | Observe the unexpected administrative access |

The important difference was that I stopped focusing on the role value and started investigating the application's authentication state.

## 10. Root Cause Analysis

The root cause was insufficient enforcement of authentication state transitions.

The application implemented authentication as a multi-stage process but did not correctly validate whether the required stages had been completed before granting access.

It appeared to rely on the assumption that:

> Users will always complete the role-selection stage after successfully submitting their login credentials.

However, an attacker can interrupt this expected sequence by manipulating HTTP requests through an intercepting proxy.

A secure authentication implementation should maintain explicit server-side states.

For example:

```
Unauthenticated
       |
       v
Credentials Validated
       |
       v
Role Selection Pending
       |
       v
Role Selection Validated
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

If the role-selection stage is skipped, the application should reject access to protected functionality.

It should never treat an incomplete authentication workflow as a fully authenticated and authorized session.

## 11. Security Impact

Depending on the application's implementation, a flawed authentication state machine can result in:

- **Authentication Bypass:** An attacker may access protected functionality without completing the required authentication stages.
- **Privilege Escalation:** An attacker may obtain privileges that should not be available to their account.
- **Unauthorized Administrative Access:** Administrative interfaces may become accessible through unexpected authentication states.
- **Unauthorized Account Management:** Attackers may gain the ability to modify or delete other users' accounts.

In this lab, the demonstrated impact was unauthorized access to the administrative interface and the ability to delete the user `carlos`.

## 12. Mitigation

To prevent this type of vulnerability:

1. **Enforce Server-Side State Transitions:** Every authentication stage must be validated on the server.
2. **Validate Authentication Completion:** Protected endpoints must verify that all mandatory authentication stages have been completed.
3. **Maintain Explicit Session States:** Use clearly defined states such as unauthenticated, credentials validated, role selection pending, and fully authenticated.
4. **Reject Unexpected Transitions:** Requests that skip mandatory authentication stages should not be accepted.
5. **Separate Authentication and Authorization:** Successfully validating credentials should not automatically grant administrative privileges.
6. **Apply Independent Authorization Checks:** Administrative endpoints must verify the user's actual permissions on every request.
7. **Handle Incomplete Authentication Safely:** Interrupted authentication workflows should not result in elevated or unintended privileges.

## 13. My Key Learnings

This lab taught me to look beyond individual parameters and investigate how the entire authentication workflow behaves.

Initially, I tried manipulating the role parameter because I thought the vulnerability might be related to role assignment.

However, after those attempts failed, I changed my approach.

I started questioning whether the application actually required every authentication stage to be completed.

That question eventually led me to the vulnerability.

A few important things I learned:

- Authentication is not just about validating a username and password. It also involves managing the application's authentication state.
- Applications must not assume that users will follow the intended sequence of requests.
- Burp Suite Intercept allows me to forward, modify, and drop requests to investigate unexpected application behavior.
- Dropping an intermediate request can reveal weaknesses in multi-stage authentication workflows.
- Authentication and authorization are separate security mechanisms.
- Protected endpoints must independently validate the user's authentication state and permissions.
- A failed parameter-manipulation attempt does not mean the entire functionality is secure. Sometimes the weakness exists in the workflow rather than the parameter.

### Final Takeaway

**Authentication is not just about validating credentials; it is also about correctly managing the application's state throughout the entire authentication workflow.**

The most important thing I learned from this lab was to question what happens when an expected authentication step never occurs.

Instead of only testing whether I could manipulate the role assigned to an account, I investigated whether I could bypass the stage responsible for assigning that role.

As a penetration tester, I should investigate what happens when authentication requests are skipped, interrupted, repeated, or accessed in an unexpected order.

Sometimes, the vulnerability is not in the individual authentication requests but in how the application handles transitions between them.

---

## Related Notes

- Authentication
- Authentication Bypass
- Broken Authentication
- State Machine Vulnerabilities
- Access Control
- Privilege Escalation
- Burp Suite
- HTTP Request Manipulation

#PortSwigger #Authentication #AuthenticationBypass #StateMachine #BurpSuite #WebSecurity
