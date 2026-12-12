# Lab 01: Excessive trust in client-side controls

![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=flat-square)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Business%20Logic-red?style=flat-square)

## 1. Lab Overview

This lab demonstrates a Business Logic Vulnerability caused by excessive trust in client-side controls.

The application contains a purchasing workflow that relies on client-supplied values when processing product prices. Instead of independently validating the price on the server, the application accepts the price parameter submitted by the client.

By intercepting and modifying the HTTP request using Burp Suite, it is possible to manipulate the product price and purchase an expensive item for an unintended amount.

The objective is to purchase a **Lightweight "l33t" Leather Jacket** using the available store credit.

### Lab Objective

1. Log in to the application using the provided credentials.
2. Identify the purchasing workflow.
3. Intercept the cart request using Burp Suite.
4. Identify the client-controlled `price` parameter.
5. Manipulate the price value in the HTTP request.
6. Complete the purchase of the Lightweight "l33t" Leather Jacket.
7. Successfully solve the lab.

**Credentials provided by the lab:**

| Username | Password |
|---|---|
| `wiener` | `peter` |

## 2. Understanding the Business Logic Flaw

Before attempting the exploit, I examined the application's purchasing workflow.

The application provides an initial store credit of $100. However, the price of the Lightweight "l33t" Leather Jacket is significantly higher than the available balance.

Under normal circumstances, the purchase should fail because the product price exceeds the user's available credit.

However, the application contains a business logic flaw: it trusts the price value submitted by the client.

### What Is Excessive Trust in Client-Side Controls?

Client-side controls are elements or values that are controlled by the user's browser.

Examples include:

- Product prices
- Quantity values
- Discount amounts
- Shopping cart totals
- Account balances
- Purchase limits

These values can be modified using browser developer tools or by intercepting HTTP requests through a proxy such as Burp Suite.

**Important observation:**

Client-side validation should never be considered a security boundary. All security-critical values must be independently validated on the server.

## 3. Inspecting the Purchasing Workflow

I logged in using the provided credentials and navigated to the product page.

The Lightweight "l33t" Leather Jacket was listed at a price higher than my available store credit.

I then added the product to the cart and inspected the application's HTTP traffic using Burp Suite.

The objective was to identify which parameters were being submitted when adding the product to the shopping cart.

The following screenshots demonstrate the successful purchase and the application's response to the manipulated cart requests.

![Successful purchase of the Lightweight l33t Leather Jacket](screenshots/01-lab-solved.png)

**Important observation:**

The application processes the purchase using values submitted through the client-side request. This creates an opportunity to manipulate the purchasing workflow.

## 4. Identifying the Client-Controlled Price Parameter

After adding the product to the cart, I intercepted the corresponding HTTP request in Burp Suite.

The request was sent to the `/cart` endpoint using the POST method.

The relevant request body contained the following parameters:

```http
productId=1&redir=PRODUCT&quantity=1&price=133700
```

The important parameter is:

```http
price=133700
```

This parameter represents the product price submitted by the client.

Instead of independently retrieving the product's actual price from a trusted server-side source, the application relies on the value received in the request.

This is the primary weakness exploited in this lab.

![Intercepted cart request containing the price parameter](screenshots/02-cart-price-parameter.png)

**Key finding:**

The `price` parameter is client-controlled and can be modified before the request reaches the server.

## 5. Exploitation Approach: Manipulating the Product Price

Once I identified the vulnerable parameter, I modified the request using Burp Suite.

The original request contained:

```http
productId=1&redir=PRODUCT&quantity=1&price=133700
```

I changed the price parameter to a significantly lower value:

```http
productId=1&redir=PRODUCT&quantity=1&price=13
```

The modified request was then forwarded to the application.

The following screenshot shows the manipulated request.

![Modified cart request with the reduced product price](screenshots/03-manipulated-price.png)

### Why Does This Work?

The application accepts the price value supplied by the client instead of enforcing the actual product price on the server.

As a result:

1. The client submits the original product information.
2. The attacker intercepts the POST request.
3. The `price` parameter is modified.
4. The modified request is forwarded to the server.
5. The application processes the purchase using the manipulated value.

This allows the attacker to bypass the intended purchasing restrictions.

## 6. Completing the Purchase

After modifying the price parameter, I forwarded the request and continued with the checkout process.

The application accepted the manipulated price and allowed the purchase to proceed.

The final order confirmation demonstrated that the purchase was successfully completed.

The lab displayed the following confirmation:

- Product: Lightweight "l33t" Leather Jacket
- Store credit remaining: $75.60
- Order status: Your order is on its way!

![Lab completion confirmation showing the successful purchase](screenshots/01-lab-solved.png)

The application displayed the successful lab completion message:

**Congratulations, you solved the lab!**

## 7. Complete Exploitation Flow

The overall attack can be understood through the following sequence:

```text
Attacker logs into the application
                 |
                 v
       Navigates to the product page
                 |
                 v
       Adds the expensive jacket to cart
                 |
                 v
       Intercepts the POST /cart request
                 |
                 v
       Identifies the price parameter
                 |
                 v
       Modifies the submitted price value
                 |
                 v
       Forwards the modified HTTP request
                 |
                 v
       Application accepts the manipulated price
                 |
                 v
       Attacker proceeds with checkout
                 |
                 v
       Purchase successfully completed
                 |
                 v
             LAB SOLVED
```

The vulnerability exists because the application trusts a security-critical value supplied by the client.

## 8. Why This Attack Works

The application does not properly validate the product price on the server side.

In a secure purchasing workflow, the server should retrieve the actual product price from a trusted database using the product identifier.

However, in this lab, the application accepts the price submitted through the HTTP request.

The attack works because:

- The product price is included in the client-side request.
- The attacker can intercept and modify HTTP parameters.
- The server does not properly enforce the original product price.
- The manipulated value is accepted during purchase processing.

This allows an attacker to purchase products for unintended prices.

**The fundamental issue is the trust boundary between the client and the server.**

Anything submitted by the client must be treated as untrusted input.

## 9. Important Observations

### Client-Side Values Can Be Manipulated

Values displayed or submitted through the browser are not inherently trustworthy.

An attacker can modify request parameters using tools such as Burp Suite, regardless of whether the original interface allows those values to be edited.

### The `price` Parameter Is Security-Critical

The `price` parameter directly influences the purchasing process.

If the server accepts this value without independent validation, an attacker can manipulate the final purchase amount.

### Intercepting HTTP Requests Is Important

Burp Suite makes it possible to inspect and modify HTTP requests before they reach the application.

This is particularly useful when testing business logic vulnerabilities because important application decisions may depend on request parameters.

### Business Logic Vulnerabilities Are Not Always Traditional Technical Bugs

The application may function correctly from a technical perspective while still implementing insecure business rules.

In this case, the purchasing workflow operates, but its trust in client-controlled pricing makes the application vulnerable.

## 10. Root Cause

The root cause of this vulnerability is excessive trust in client-side input.

The application relies on the `price` parameter submitted through the POST request instead of independently determining the product price on the server.

This creates an opportunity for an attacker to modify the price before the application processes the purchase.

The application should never allow the client to determine the authoritative price of a product.

## 11. Security Lessons and Mitigation

This lab demonstrates why all security-critical business decisions must be enforced on the server side.

Recommended security measures include:

1. **Server-Side Price Validation:** Always retrieve the actual product price from a trusted server-side database rather than accepting the client-submitted price.

2. **Treat Client Input as Untrusted:** Never trust values submitted through HTTP requests, even if they originate from the application's own interface.

3. **Validate Product Identifiers:** Verify that the requested product exists and that the user is authorized to purchase it.

4. **Calculate Totals on the Server:** The server should independently calculate the total amount using trusted product prices and validated quantities.

5. **Enforce Purchase Restrictions:** Validate available account balance, inventory, discounts, and other purchasing conditions on the server.

6. **Perform Atomic Transaction Validation:** Ensure that price verification, balance checks, and purchase processing occur consistently to prevent manipulation during checkout.

**Important:** Hiding or disabling price fields on the frontend does not prevent an attacker from modifying HTTP requests. Security-critical business logic must always be enforced on the backend.

## 12. Key Takeaway

The most important lesson from this lab is that **client-side controls cannot be trusted to enforce business rules**.

Any value transmitted from the browser can be intercepted and modified before reaching the server.

In this lab, the application trusted the client-controlled `price` parameter, allowing the attacker to manipulate the product price and complete a purchase for an unintended amount.

This demonstrates how a simple failure in server-side business logic validation can lead to financial impact.

**Final concept to remember:**

> Never trust the client to determine the price of a product. Always calculate and validate security-critical business values on the server side.
