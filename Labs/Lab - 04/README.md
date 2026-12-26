# Lab 04: Inconsistent handling of exceptional input

<p align="center">
  <img src="https://img.shields.io/badge/Difficulty-Practitioner-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Category-Business%20Logic%20Vulnerability-blue?style=for-the-badge">
</p>

## 📌 Lab Overview

This lab demonstrates a business logic vulnerability caused by inconsistent handling of exceptionally long user input during the account registration process.

The application restricts administrative access to users whose email addresses end with `@dontwannacry.com`. However, different components of the application handle exceptionally long email addresses inconsistently.

By exploiting this behavior, it is possible to construct an email address that allows the verification email to reach the provided Exploit Server while the application's account representation ends with the trusted `@dontwannacry.com` domain.

This allows an attacker to bypass the email-domain restriction and obtain administrative access.

### 🎯 Lab Objective

Gain access to the administrative panel and delete the user `carlos` by exploiting inconsistent input handling during account registration.

---

## 🔍 1. Initial Investigation

The application provides an account registration functionality and an administrative interface.

After registering a normal account using the email address provided by PortSwigger, an attempt was made to access the administrative panel through:

```http
GET /admin
```

The application returned the following message:

```text
Admin interface only available if logged in as a DontWannaCry user
```

This revealed that administrative authorization was restricted to accounts associated with the `@dontwannacry.com` email domain.

However, registering directly with this domain was not practical because the lab only provided an accessible inbox through the Exploit Server.

### Identifying the Administrative Restriction

The following screenshot demonstrates the access restriction imposed by the application.

![Administrative access restriction](screenshots/admin_pass.png)

The objective was therefore to investigate whether the registration process could be manipulated to create an account recognized as a trusted-domain user while still receiving the registration confirmation email through the Exploit Server.

---

## ⚔️ 2. Investigating Email Handling with Burp Suite

The registration functionality was examined to understand how the application processed submitted email addresses.

The registration request was intercepted using Burp Suite.

The relevant request parameters were:

```http
POST /register HTTP/2
Content-Type: application/x-www-form-urlencoded

csrf=CSRF_TOKEN&username=leo&email=attacker@exploit-server.net&password=1234
```

The `email` parameter was identified as the primary testing target.

The application needed to process the email address for multiple purposes:

- Sending account verification emails.
- Registering and storing the account details.
- Displaying the registered email address.
- Determining whether the account qualified for administrative access.

This provided an opportunity to investigate whether exceptionally long email addresses were handled consistently across these operations.

---

## 🧪 3. Testing Exceptional Input Using Burp Intruder

To investigate the application's handling of long email addresses, the registration request was sent to Burp Intruder.

The payload insertion position was configured at the beginning of the email address, before the `@` symbol.

The objective was to generate progressively longer email addresses and observe how the application handled them.

### Step 1: Configure the Intruder Request

The registration request was configured using the **Sniper** attack type.

The payload insertion point was placed before the original email address.

### Step 2: Configure the Payload

The **Character blocks** payload type was selected.

The following configuration was used:

| Configuration | Value |
|---|---|
| Payload Type | Character blocks |
| Base String | `A` |
| Minimum Length | `100` |
| Maximum Length | `1000` |
| Step | `100` |
| Payload Count | `10` |

This configuration generated progressively longer strings containing the character `A`.

The generated payloads were:

```text
Payload 1: 100 A characters
Payload 2: 200 A characters
Payload 3: 300 A characters
Payload 4: 400 A characters
Payload 5: 500 A characters
Payload 6: 600 A characters
Payload 7: 700 A characters
Payload 8: 800 A characters
Payload 9: 900 A characters
Payload 10: 1000 A characters
```

### Intruder Payload Configuration

![Burp Intruder character block payload configuration](screenshots/payload_configuration.png)

### Step 3: Configure the Registration Request

The registration request was configured with the payload position in the email parameter.

![Burp Intruder registration request configuration](screenshots/configuring_in_intruder.png)

The attack was executed to observe how the application handled the generated email addresses.

---

## 📧 4. Investigating the Exploit Server Responses

After executing the Intruder attack, the Exploit Server inbox was inspected.

The Exploit Server supports receiving emails addressed to its domain and associated subdomains.

This behavior was important because it allowed registration emails to be delivered even when additional domain components were included in the email address.

### Observing the Verification Emails

The following screenshot shows the registration emails received by the Exploit Server.

![Registration emails received by the Exploit Server](screenshots/final_payload_email.png)

The generated email addresses demonstrated that the email delivery mechanism could process the exceptionally long registration inputs.

However, the application's account representation needed further investigation.

---

## 📏 5. Identifying the 255-Character Limit

After completing account registration and email verification, the application's **My Account** page was inspected.

An important observation was made.

Although the original submitted email address contained substantially more characters, the email displayed in the account page contained only 255 characters.

To verify this observation, the displayed email address was copied and examined using a Linux terminal.

The following command was used:

```bash
read -r s; printf '%s' "$s" | tr -cd 'A' | wc -c
```

### Command Explanation

| Command | Purpose |
|---|---|
| `read -r s` | Reads the input string. |
| `printf '%s' "$s"` | Prints the supplied string without additional formatting. |
| `tr -cd 'A'` | Removes every character except uppercase `A`. |
| `wc -c` | Counts the remaining characters. |

The command returned:

```text
255
```

This confirmed that the displayed account email contained 255 `A` characters in the tested case.

### Terminal Verification

![Terminal output confirming the 255-character count](screenshots/count_255.png)

### My Account Observation

![My Account displaying the truncated email address](screenshots/255.png)

### Security Observation

The testing revealed an inconsistency between the email delivery mechanism and the account representation.

- The email delivery mechanism processed the longer submitted email address.
- The account functionality displayed only the first 255 characters.
- The portion of the original email address beyond this limit was not displayed.

This behavior suggested that the application was handling the full email address and its stored or displayed representation differently.

The 255-character observation provided the basis for constructing the final payload.

---

## 🧮 6. Constructing the Final Payload

The administrative authorization mechanism required the email address to end with:

```text
@dontwannacry.com
```

The length of this trusted-domain suffix is 17 characters.

The observed account representation limit was 255 characters.

Therefore, the required number of `A` characters was calculated as follows:

```text
Observed character limit = 255

Trusted domain suffix = 17

255 - 17 = 238
```

The final account representation needed to contain:

```text
238 A characters + @dontwannacry.com
```

Total:

```text
238 + 17 = 255 characters
```

### Final Payload Structure

The Exploit Server domain was appended after the trusted domain to ensure that the registration email could still be delivered to the accessible inbox.

The resulting email structure was:

```text
[238 A characters]@dontwannacry.com.exploit-server.net
```

Here, `exploit-server.net` represents the lab-provided Exploit Server domain, including its unique lab-specific identifier.

### Expected Processing Behavior

**Full submitted email:**

```text
[238 A characters]@dontwannacry.com.exploit-server.net
```

**First 255 characters:**

```text
[238 A characters]@dontwannacry.com
```

This construction allowed the email verification message to be delivered through the Exploit Server while the account representation ended with the trusted administrative domain.

The discrepancy between the full email address and its truncated representation was the central element of the exploit.

---

## 🚀 7. Exploitation and Successful Registration

The calculated payload was submitted through the registration functionality.

The application processed the registration request, and the verification email was successfully delivered to the Exploit Server.

After opening the verification email and following the registration confirmation link, the account registration was completed.

The resulting account was then inspected through the My Account page.

The displayed email address contained the trusted suffix:

```text
@dontwannacry.com
```

This indicated that the account was being recognized as belonging to the trusted domain.

### Successful Payload

![My Account displaying the successfully manipulated email address](screenshots/payload_success.png)

The registration process successfully produced an account whose displayed email representation satisfied the administrative domain requirement.

---

## 🔐 8. Gaining Administrative Access

With the account successfully registered and verified, the administrative interface was accessed again.

```http
GET /admin
```

Unlike the previous attempt, the application granted access to the administrative panel.

The admin interface displayed the registered users and their associated deletion functionality.

This confirmed that the manipulated account had successfully bypassed the domain-based administrative restriction.

### Administrative Panel

![Successfully accessed administrative panel](screenshots/admin_panel.png)

---

## ✅ 9. Completing the Lab

After obtaining administrative access, the user list was inspected.

The target account was identified:

```text
carlos
```

The administrative deletion functionality was used to remove the account.

The application returned:

```text
User deleted successfully!
```

The lab subsequently displayed the completion message:

```text
Congratulations, you solved the lab!
```

### Lab Completion

![Successful deletion of Carlos and lab completion](screenshots/lab_Solved.png)

The lab was successfully completed.

---

## 🔬 10. Root Cause Analysis

The root cause of this vulnerability was inconsistent handling of exceptionally long email addresses across different application components.

The application used the submitted email address for multiple operations:

1. Email delivery and account verification.
2. Account registration and email representation.
3. Administrative authorization.

However, these components did not consistently process the same input.

The email delivery mechanism processed the longer address, whereas the account representation was limited to 255 characters.

This allowed the trusted-domain suffix to appear at the end of the truncated representation.

Consequently, the application's administrative authorization logic accepted an account that should not have qualified for the trusted domain.

The underlying issue was a failure to enforce consistent validation and canonicalization of security-sensitive input throughout the registration and authorization workflow.

---

## 💥 11. Security Impact

If this vulnerability existed in a real-world application, an attacker could potentially:

- **Privilege Escalation:** Obtain administrative privileges by manipulating account registration input.
- **Authorization Bypass:** Circumvent domain-based access restrictions.
- **Identity Validation Issues:** Exploit inconsistencies between email verification and account representation.
- **Unauthorized Administrative Operations:** Gain access to functionality intended exclusively for trusted users.
- **Account Integrity Compromise:** Cause different application components to interpret the same email address differently.

The actual impact depends on how the application implements email verification, account storage, and authorization checks.

---

## 🛡️ 12. Mitigation

Recommended security measures include:

1. **Consistent Input Validation:** Apply the same validation rules across registration, email verification, account storage, and authorization.

2. **Enforce Maximum Input Lengths:** Reject exceptionally long email addresses before processing them rather than silently truncating security-sensitive values.

3. **Prevent Inconsistent Truncation:** Ensure that different application components never make security decisions using different representations of the same input.

4. **Validate the Complete Email Address:** Perform email-domain validation against the complete, validated email address.

5. **Use Proper Email Parsing:** Avoid relying on simple suffix comparisons or assumptions about the position of a trusted domain.

6. **Separate Authentication and Authorization:** Do not grant administrative privileges solely because an email address appears to belong to a trusted domain.

7. **Apply Server-Side Validation:** Ensure that all security-critical input restrictions are enforced on the server.

---

## 💡 13. Key Learnings

- Exceptionally long input can expose unexpected application behavior.
- Different application components may handle the same input inconsistently.
- Input truncation can introduce security vulnerabilities when applied to authorization-related data.
- Email verification and authorization must use consistent identity representations.
- Burp Intruder can automate testing of progressively increasing input lengths.
- Character blocks payloads are useful for investigating input-length restrictions.
- Business logic vulnerabilities can arise from inconsistencies between otherwise legitimate application functionalities.
- Security-critical decisions must never depend on incomplete or inconsistently processed user input.

---

## 📝 14. Final Takeaway

This lab demonstrates how inconsistent handling of exceptionally long input can introduce a serious business logic vulnerability.

The application relied on email addresses to enforce administrative access restrictions but failed to process exceptionally long email addresses consistently across its registration, email delivery, and authorization workflows.

By identifying the observed 255-character limit, investigating the email delivery behavior, and constructing a carefully calculated payload, it was possible to create an account whose truncated email representation ended with the trusted `@dontwannacry.com` domain.

This resulted in administrative access and allowed the deletion of the user `carlos`.

**The key lesson: Input validation must remain consistent throughout an application's entire processing workflow. A security control is ineffective if different components interpret the same user input differently.**

---

<p align="center">
  <b>Understand the logic. Identify the flaw. Challenge the assumptions. Secure the application.</b>
</p>
