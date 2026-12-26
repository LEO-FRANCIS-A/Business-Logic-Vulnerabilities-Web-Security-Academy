# Lab 04: Inconsistent handling of exceptional input

> [!NOTE]
> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Practitioner
> - **Status:** Solved
> - **Tools:** Burp Suite, Burp Intruder, Exploit Server

## 1. Lab Objective

The objective of this lab was to gain access to the administrative panel and delete the user `carlos`.

Initially, the application provided me with an email address associated with the lab's Exploit Server.

My first objective was to understand the registration workflow and investigate how the application handled email addresses.

I eventually discovered that administrative access was restricted to users whose email addresses ended with:

```text
@dontwannacry.com
```

However, there was a problem.

I didn't have access to an actual `@dontwannacry.com` email account.

I needed to find a way to register an account that the application recognized as belonging to the trusted domain while still receiving the verification email in my accessible Exploit Server inbox.

## 2. My Initial Approach

I started by registering a normal account.

I used the email address provided by the lab and registered an account with the username `leo`.

After completing the registration and logging in, I wanted to understand whether there was any administrative functionality available.

I tried accessing the following endpoint:

```http
GET /admin
```

However, the application returned:

```text
Admin interface only available if logged in as a DontWannaCry user
```

This was my first important observation.

The application restricted administrative access based on the user's email domain.

If I wanted to access the admin panel, I needed to register an account using an email address ending with `@dontwannacry.com`.

## 3. Understanding the Registration Problem

After identifying the restriction, I went back to the registration functionality.

I understood that if I registered an account using an email address ending with:

```text
@dontwannacry.com
```

the application would potentially recognize me as a trusted user.

However, there was another restriction.

The registration process required email verification.

The application sent a verification email to the address provided during registration. I had to open that email and follow the confirmation link to complete the registration.

The problem was that I only had access to the lab-provided Exploit Server inbox.

If I registered using an actual `@dontwannacry.com` address, the verification email would be sent to an inbox that I couldn't access.

Therefore, I couldn't simply register using the trusted domain.

### The Problem I Needed to Solve

I needed an email address that could satisfy both conditions:

1. The application should recognize the account as belonging to `@dontwannacry.com`.
2. The verification email should still be delivered to my accessible Exploit Server inbox.

Initially, I was confused about how to achieve this.

I also wondered how I could experiment with multiple registration attempts when I didn't have an option to delete my previously registered account and reuse the same email address.

This was where I started investigating the email-handling behavior more closely.

## 4. Investigating the Email Registration Request

I intercepted the registration request using Burp Suite.

The relevant request was:

```http
POST /register HTTP/2
Content-Type: application/x-www-form-urlencoded

csrf=CSRF_TOKEN&username=leo&email=attacker@exploit-server.net&password=1234
```

The important parameter was:

```text
email
```

I wanted to understand how the application processed the submitted email address.

One interesting observation from the Exploit Server was that its email client displayed messages addressed to its domain and all associated subdomains.

This meant that the inbox could receive emails addressed to the lab's Exploit Server domain, including its subdomains.

I started thinking about whether I could manipulate the email address while keeping the verification email within the Exploit Server's accepted domain.

## 5. An Unexpected Problem: CSRF Token

Before experimenting with the email parameter, I tried manipulating the registration request using Burp Repeater.

However, I encountered an unexpected problem.

After confirming an email through the inbox, when I attempted to reuse and modify the registration request, the application returned an invalid CSRF token error.

Initially, I was confused because I thought I could simply reuse the same request and continue experimenting.

I eventually realized that the registration request contained a CSRF token associated with the current application state.

After completing the previous registration and verification process, the token or session context had changed.

Therefore, reusing the earlier request was not working.

### How I Worked Around It

Instead of continuing with the old request, I started a new registration process.

I created another registration attempt using a different email address, such as:

```text
leo@gmail.com
```

I made sure to capture the registration request before completing email verification.

This gave me a fresh registration request that I could experiment with in Burp Repeater and Intruder.

This was an important troubleshooting lesson for me.

When testing registration functionality, I need to pay attention to session state and CSRF tokens rather than assuming that an old request will remain valid.

## 6. My Next Experiment: Testing Long Email Addresses

After getting a fresh registration request, I started experimenting with the email parameter.

Initially, I didn't think about using exceptionally long email addresses.

I was mainly focused on manipulating the existing email address to make it satisfy the trusted-domain restriction.

However, I decided to investigate how the application handled unusually long input.

I sent the registration request to Burp Intruder.

My intention was to insert additional characters into the email address and observe how the application processed them.

### 6.1 Configuring Burp Intruder

I selected the Sniper attack type.

For the payload configuration, I selected:

**Character blocks**

My configuration was:

|Configuration|Value|
|---|---|
|Attack type|Sniper|
|Payload type|Character blocks|
|Base string|`A`|
|Minimum length|100|
|Maximum length|1000|
|Step|100|

This generated progressively longer strings containing the character `A`.

The payloads were:

```text
100 A characters
200 A characters
300 A characters
400 A characters
500 A characters
600 A characters
700 A characters
800 A characters
900 A characters
1000 A characters
```

I configured the payload position within the email parameter.

I then executed the attack to observe how the application handled these longer email addresses.

## 7. Investigating the Exploit Server Inbox

After executing the Intruder attack, I inspected the Exploit Server inbox.

I noticed that the application was processing the longer email addresses and that registration emails were reaching the Exploit Server.

This was important because it confirmed that the email delivery mechanism could handle the additional characters and the Exploit Server domain structure.

However, I still needed to understand how the application represented the registered email address internally.

The email delivery behavior alone wasn't enough to solve the lab.

## 8. My Important Discovery: The 255-Character Limit

After registering an account and examining the My Account page, I noticed something interesting.

The email address displayed by the application was much shorter than the original email address I had submitted.

It appeared that the displayed email address was being truncated.

I wanted to verify the exact number of characters.

So I copied the displayed email address and examined it using my Linux terminal.

I used the following command:

```bash
read -r s; printf '%s' "$s" | tr -cd 'A' | wc -c
```

The command returned:

```text
255
```

I also captured the email displayed in the My Account page.

This was my biggest discovery in the lab.

The application was handling the email address differently across its functionality.

- The email delivery mechanism processed the longer submitted address.
- The account representation displayed only 255 characters.
- The remaining portion of the original address was not visible in the displayed account email.

This inconsistency gave me an opportunity to construct an email address that would satisfy the administrative domain restriction after truncation.

## 9. Constructing the Final Email Address

Once I discovered the 255-character limit, I started thinking about how to use it.

The application required the email address to end with:

```text
@dontwannacry.com
```

The length of this suffix is 17 characters.

The observed account representation limit was 255 characters.

Therefore, I calculated the required number of `A` characters:

```text
Total character limit = 255

Trusted domain suffix = 17

255 - 17 = 238
```

This meant I needed:

```text
238 A characters + @dontwannacry.com
```

The total length would be:

```text
238 + 17 = 255 characters
```

### Understanding the Final Payload Structure

The idea was to construct an email address that contained the trusted domain within the first 255 characters while keeping the Exploit Server domain after it.

The structure was:

```text
[238 A characters]@dontwannacry.com.exploit-server.net
```

Here, `exploit-server.net` represents the lab-provided Exploit Server domain, including its unique identifier.

The expected behavior was:

**Original submitted email:**

```text
[238 A characters]@dontwannacry.com.exploit-server.net
```

**First 255 characters:**

```text
[238 A characters]@dontwannacry.com
```

This was the important part.

The email delivery mechanism could process the complete address and deliver the verification email to the Exploit Server.

Meanwhile, the account representation was limited to 255 characters, leaving the trusted domain at the end of the displayed address.

This was the inconsistency I wanted to exploit.

## 10. Successful Registration

After calculating the required number of characters, I constructed the final payload and submitted it through the registration functionality.

The application processed the registration request.

The verification email was delivered to my Exploit Server inbox.

I opened the email and followed the registration confirmation link.

After completing the verification process, I inspected the My Account page again.

The displayed email address now ended with:

```text
@dontwannacry.com
```

This indicated that the account representation satisfied the trusted-domain requirement.

I had finally managed to solve the registration problem.

## 11. Gaining Administrative Access

After successfully registering and verifying the account, I attempted to access the administrative panel again.

I navigated to:

```http
GET /admin
```

This time, the application allowed me to access the administrative interface.

The admin panel displayed the registered users and their associated deletion functionality.

This confirmed that the manipulated account had successfully bypassed the domain-based administrative restriction.

## 12. Completing the Lab

The objective was to delete the user:

```text
carlos
```

I located the user in the administrative panel and used the available Delete functionality.

The application displayed:

```text
User deleted successfully!
```

The lab then displayed the successful completion message:

> Congratulations, you solved the lab!

The lab was successfully completed.

## 13. What I Understood

### Inconsistent Input Handling

My biggest takeaway was that different components of an application might process the same input differently.

In this case, the registration and email delivery functionality handled the longer email address, while the account representation was limited to 255 characters.

This difference created the vulnerability.

### Input Truncation Can Affect Authorization

I initially thought that the 255-character limit was just an application limitation.

However, I eventually understood that truncation becomes a security problem when the truncated value is used for security-sensitive decisions.

The application was relying on an email representation that didn't necessarily match the complete address originally submitted.

### Email Verification and Authorization Must Be Consistent

The application used the email address for both verification and administrative authorization.

However, these operations didn't consistently handle the complete input.

This allowed me to satisfy the email verification requirement through the Exploit Server while obtaining an account representation that matched the trusted domain.

### CSRF Tokens and Session State Matter

Another thing I learned was that registration requests are associated with session state.

I initially struggled when Burp Repeater returned an invalid CSRF token error.

I eventually understood that I needed a fresh registration request rather than continuing to reuse an outdated one.

## 14. Root Cause

The root cause was inconsistent handling of exceptionally long email addresses across different application components.

The application processed the submitted email address for:

1. Sending verification emails.
2. Registering and representing account details.
3. Determining whether the account qualified for administrative access.

However, these components did not consistently handle the same input.

The email delivery functionality processed the longer address, while the account representation was limited to 255 characters.

This allowed the trusted domain to appear at the end of the truncated representation.

As a result, the administrative authorization mechanism accepted an account that should not have qualified for the trusted domain.

## 15. Security Lessons and Mitigation

Some important security measures to prevent this vulnerability:

1. **Consistent Input Validation:** Apply consistent validation rules throughout registration, email verification, account storage, and authorization.
2. **Enforce Maximum Input Lengths:** Reject exceptionally long email addresses instead of silently truncating them.
3. **Prevent Inconsistent Truncation:** Ensure that different application components do not make security decisions using different representations of the same input.
4. **Validate the Complete Email Address:** Perform domain validation against the complete, validated email address.
5. **Use Proper Email Parsing:** Avoid relying on simple suffix comparisons or assumptions about the position of a trusted domain.
6. **Separate Authentication and Authorization:** Administrative privileges should not be granted solely because an email address appears to belong to a trusted domain.
7. **Enforce Server-Side Validation:** Security-critical restrictions must always be enforced on the server.

## 16. My Key Takeaway

This lab was initially confusing because I couldn't figure out how to register using the trusted domain while still receiving the verification email through my available inbox.

I also struggled with the CSRF token issue when trying to reuse registration requests in Burp Repeater.

However, after experimenting with exceptionally long email addresses using Burp Intruder, I discovered the 255-character limitation.

That discovery helped me understand how the application was processing the email address differently across its registration and account functionality.

By constructing the email address around that limitation, I managed to satisfy the trusted-domain requirement, access the administrative panel, and delete the user `carlos`.

**The biggest lesson from this lab is that the same user input must be handled consistently throughout an application's entire workflow.**

A validation mechanism can become ineffective when different components interpret the same input differently.

---

## Related Topics

- Business Logic Vulnerabilities
- Input Validation
- Input Truncation
- Authentication and Authorization
- Privilege Escalation
- Burp Suite Intruder
- CSRF
- Server-Side Validation

#PortSwigger #BusinessLogicVulnerabilities #InputValidation #InputTruncation #PrivilegeEscalation #BurpSuite
