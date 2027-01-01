# Lab 08: Authentication bypass via flawed state machine

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/Difficulty-Practitioner-orange?style=for-the-badge" alt="Difficulty">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge" alt="Status">
</p>

## 📌 1. Lab Overview

This lab demonstrates an authentication vulnerability caused by a **flawed state machine in the login workflow**.

The application implements a multi-stage authentication process. After submitting valid login credentials, users are redirected to a role-selection page, where they must select their intended role before proceeding.

However, the application makes an incorrect assumption about the sequence of events in this workflow. It does not properly handle the situation where the role-selection stage is interrupted or skipped.

By intercepting and dropping the role-selection request using Burp Suite, it is possible to manipulate the application's authentication state and gain access to administrative functionality.

### 🎯 Objective

Exploit the flawed authentication state machine to:

- Bypass the intended login workflow.
- Access the administrative interface.
- Delete the user `carlos`.

### Initial Credentials

```text
Username: wiener
Password: peter
```

---

## 🔍 2. Initial Investigation

I started by accessing the lab's login page and examining the authentication process.

The application provided the following login interface, where I entered the credentials supplied by the lab.

![Initial login page](screenshots/login_wiener.png)

After submitting the credentials, I observed that the application did not immediately redirect me to the authenticated user interface.

Instead, it redirected me to another page that required selecting a role.

This indicated that authentication was implemented as a multi-stage process rather than a single login request.

---

## 🔬 3. Understanding the Authentication Workflow

After observing the application's behavior through Burp Suite, I identified three important requests involved in the login process.

### Normal Authentication Sequence

```text
1. POST /login
       |
       v
2. GET /role-selector
       |
       v
3. POST /role-selector
       |
       v
4. Authenticated Application Interface
```

The requests served the following purposes:

| Step | HTTP Method | Endpoint | Purpose |
|---|---|---|---|
| 1 | POST | `/login` | Submit username and password |
| 2 | GET | `/role-selector` | Retrieve the role-selection page |
| 3 | POST | `/role-selector` | Submit the selected role |

### Step 1: Role Selection

After submitting the login credentials, the application redirected me to the role-selection interface.

The page provided two available roles:

- User
- Content Author

There was no administrator option available in the role-selection interface.

![Role selection interface](screenshots/role_selector.png)

This was an important observation because the application required an additional interaction after the initial login request.

### Step 2: Observing the Login Requests

I enabled interception in Burp Suite and monitored the requests generated during authentication.

After submitting the login credentials, the application generated a POST request to `/login`.

I forwarded the request through Burp Suite and observed the subsequent request to the role-selection endpoint.

![Forwarding the login request](screenshots/post_login_forward.png)

At this stage, the expected authentication workflow was clear:

1. Submit valid credentials.
2. Load the role-selection page.
3. Submit the selected role.
4. Continue into the application.

---

## ⚠️ 4. Identifying the State Machine Weakness

After understanding the normal authentication sequence, I started examining what would happen if the application did not receive the role-selection request.

The main question was:

**What happens to the application's authentication state if the role-selection stage is skipped?**

The application appeared to assume that users would always complete the role-selection stage after submitting valid credentials.

However, an attacker can manipulate the sequence of HTTP requests using an intercepting proxy.

I therefore decided to interrupt the workflow and observe how the application handled this unexpected state.

---

## 💥 5. Exploiting the Authentication Bypass

To test the hypothesis, I used Burp Suite Proxy with interception enabled.

### Step 1: Submit Valid Login Credentials

I logged in using the credentials:

```text
wiener:peter
```

The application processed the login request and proceeded to the role-selection stage.

### Step 2: Identify the Role-Selection Request

After forwarding the initial login request, Burp Suite intercepted the subsequent GET request:

```http
GET /role-selector HTTP/2
```

This request was responsible for retrieving the role-selection page.

### Step 3: Drop the Role-Selection Request

Instead of forwarding the role-selection request to the server, I used Burp Suite's **Drop** functionality.

This prevented the request from being processed as part of the normal authentication workflow.

![Dropping the role-selection request](screenshots/drop_role_selector.png)

### Step 4: Observe the Application's Behavior

After dropping the request, I reloaded the application's home page.

The application allowed me to access the administrative interface instead of requiring me to complete the expected role-selection stage.

This demonstrated that the authentication state machine was not correctly enforcing the required sequence of events.

---

## 🔓 6. Accessing the Administrative Interface

After bypassing the role-selection stage, I accessed the administrative interface.

The application exposed administrative functionality that should not have been available through the intended login workflow.

![Administrative interface](screenshots/adminn_panel.png)

I then inspected the user-management section of the administrative panel.

The interface displayed the available users, including the target account `carlos`.

![Users listed in the administrative panel](screenshots/users_in_admin_panel.png)

This confirmed that the unexpected authentication state had resulted in access to administrative functionality.

---

## ✅ 7. Completing the Lab

The lab objective required deleting the user `carlos`.

Using the administrative interface, I selected the delete option associated with the target account.

The application successfully processed the deletion request.

The final screenshot shows the successful lab completion message and confirms that the target user was deleted.

![Lab successfully completed](screenshots/labb_done.png)

**Lab Status: Solved**

---

## 🧠 8. Root Cause Analysis

The root cause was a failure to properly enforce the application's authentication state transitions.

The application implemented authentication as a sequence of operations but did not correctly handle requests being interrupted or skipped.

It appeared to rely on the assumption that users would always follow the expected sequence:

```text
Login → Role Selection → Authenticated Session
```

However, the application did not safely handle the unexpected state created when the role-selection request was dropped.

Instead of ensuring that the required authentication stages had been completed before granting access, the application allowed an unintended transition that exposed administrative functionality.

### Core Developer Assumption

> Users will always complete the role-selection stage after successfully submitting their login credentials.

An attacker can challenge this assumption by manipulating the order and delivery of HTTP requests.

### Security Design Failure

A secure authentication state machine should explicitly validate the current authentication state before allowing access to protected functionality.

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
Role Selection Validated
      |
      v
Authorized Session
```

If the role-selection stage is skipped, the application should reject access to protected functionality rather than transition into an unintended state.

---

## ⚠️ 9. Security Impact

Flawed authentication state machines can introduce serious security weaknesses.

Depending on the application's implementation, these vulnerabilities may result in:

- **Authentication bypass:** Users may access protected functionality without completing all required authentication stages.
- **Privilege escalation:** An attacker may obtain access to functionality associated with a higher privilege level.
- **Administrative access:** Sensitive management interfaces may become accessible through an unintended authentication state.
- **Unauthorized account management:** Attackers may gain the ability to modify or delete other users' accounts.

In this lab, the demonstrated impact was unauthorized access to the administrative interface and the ability to delete the user `carlos`.

---

## 🛡️ 10. Mitigation

To prevent authentication state-machine vulnerabilities:

1. **Enforce server-side state transitions:** Each authentication stage must be validated by the server before proceeding.
2. **Validate authentication completion:** Protected endpoints must verify that all required authentication stages have been completed.
3. **Use explicit session states:** Maintain well-defined states such as unauthenticated, credentials validated, role selection pending, and fully authenticated.
4. **Reject unexpected transitions:** Requests that skip mandatory authentication stages should be rejected.
5. **Separate authentication from authorization:** Successfully validating credentials must not automatically grant administrative privileges.
6. **Apply authorization checks to sensitive endpoints:** Administrative functionality must independently verify the user's permissions.
7. **Invalidate incomplete authentication sessions:** Partially completed authentication flows should not be treated as fully authenticated sessions.

---

## 💡 11. Key Learnings

- Authentication workflows can contain multiple stages, and every stage must be enforced server-side.
- Applications must not assume that users will follow the intended sequence of requests.
- Burp Suite Proxy can be used to intercept, forward, and drop requests during authentication.
- Dropping a request can reveal how an application handles incomplete or unexpected workflow states.
- Authentication and authorization are separate security controls.
- Protected endpoints must verify the actual authentication and authorization state rather than relying on the browser's navigation flow.
- A secure state machine must reject invalid or incomplete state transitions.

### Final Takeaway

The most important lesson from this lab is that **authentication is not just about validating credentials; it is also about correctly managing the application's authentication state throughout the entire workflow.**

As a penetration tester, I should investigate what happens when authentication stages are skipped, repeated, interrupted, or accessed in an unexpected order.

The key question is:

> What security state does the application enter when an expected authentication step never occurs?

Testing this assumption can reveal authentication bypasses and privilege-escalation vulnerabilities that may not be discovered through ordinary login testing.

---

<p align="center">
  <b>Lab completed successfully — PortSwigger Web Security Academy</b>
</p>
