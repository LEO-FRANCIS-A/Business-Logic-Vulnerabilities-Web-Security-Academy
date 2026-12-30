# Lab 07: Insufficient workflow validation

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/Difficulty-Practitioner-orange?style=for-the-badge" alt="Difficulty">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge" alt="Status">
</p>

## 📌 1. Lab Overview

This lab demonstrates a business logic vulnerability caused by **insufficient workflow validation**.

The application implements a purchasing workflow in which users are expected to add products to their cart, proceed through checkout, and finally receive an order confirmation.

However, the application makes a flawed assumption that users will always follow the intended sequence of events.

The order-confirmation endpoint does not adequately validate whether the preceding checkout process has been completed. By directly requesting the order-confirmation endpoint and manipulating its query parameter, an attacker can bypass the expected purchasing workflow.

### 🎯 Objective

Exploit the workflow validation weakness to purchase the **Lightweight l33t leather jacket**.

### Initial Credentials

```text
Username: wiener
Password: peter
```

### Initial Store Credit

```text
$100
```

### Target Product

```text
Lightweight l33t leather jacket
Price: $1,337.00
```

---

## 🔍 2. Initial Investigation

I started by logging into the application using the credentials provided by the lab:

```text
wiener:peter
```

The application provided an initial store credit of $100.

However, the target product, the Lightweight l33t leather jacket, cost $1,337. Since my available credit was insufficient, I needed to investigate how the purchasing workflow was implemented.

Before attempting any manipulation, I purchased a cheaper product to understand the application's normal purchasing process.

During this process, I monitored the HTTP traffic using Burp Suite and identified the requests involved in the shopping workflow.

---

## 🔬 3. Mapping the Normal Purchasing Workflow

By observing the application's HTTP requests, I identified the following sequence:

```text
1. Add Product to Cart
          |
          v
2. View Shopping Cart
          |
          v
3. Proceed to Checkout
          |
          v
4. Order Confirmation
```

The corresponding endpoints were:

| Step | HTTP Method | Endpoint | Purpose |
|---|---|---|---|
| 1 | POST | `/cart` | Add a product to the cart |
| 2 | GET | `/cart` | View the current cart |
| 3 | POST | `/cart/checkout` | Submit the checkout request |
| 4 | GET | `/cart/order-confirmation` | Access the order-confirmation endpoint |

### Step 1: Adding a Product to the Cart

When I added a product using the application's interface, Burp Suite captured a POST request to the `/cart` endpoint.

The request contained the product identifier and quantity.

![Add product to cart request](screenshots/post_cart.png)

### Step 2: Viewing the Shopping Cart

After adding the product, the application sent a GET request to `/cart`.

This request retrieved the current shopping cart and displayed its contents.

![View shopping cart request](screenshots/get_cart.png)

### Step 3: Identifying the Checkout Request

While investigating the normal workflow, I also identified the checkout endpoint.

The application used the following request:

```http
POST /cart/checkout HTTP/2
```

This request contained a CSRF token and was associated with the checkout operation.

![Checkout request](screenshots/checkout.png)

The normal workflow indicated that the application expected the checkout operation to take place before reaching order confirmation.

This observation helped identify the endpoint that could potentially be accessed out of sequence.

---

## ⚠️ 4. Identifying the Workflow Validation Weakness

After mapping the normal purchasing process, I focused on the final order-confirmation endpoint.

The application appeared to assume that users would reach this endpoint only after successfully completing the checkout process.

However, an important question remained:

**Does the server independently verify that checkout has actually been completed before processing an order-confirmation request?**

To investigate this, I decided to bypass the normal browser navigation and interact with the endpoint directly through Burp Suite Repeater.

My hypothesis was that the application might trust the order-confirmation request without validating the previous workflow state.

---

## 💥 5. Exploiting the Vulnerability

I added the Lightweight l33t leather jacket to my shopping cart.

The cart contained the target product, but my available store credit was still only $100, which was insufficient to purchase an item costing $1,337.

Instead of proceeding through the normal checkout process, I captured the relevant requests and used Burp Suite Repeater to access the order-confirmation endpoint directly.

The important request was:

```http
GET /cart/order-confirmation?order-confirmed=true HTTP/2
```

Rather than submitting the checkout request through the normal workflow, I directly requested the order-confirmation URL with the parameter:

```text
order-confirmed=true
```

This allowed me to test whether the application actually checked the previous checkout state.

The server accepted the direct request and returned a successful response.

The response contained the lab's successful completion state, demonstrating that the application had failed to enforce the expected workflow sequence.

![Direct order-confirmation request](screenshots/order_confirmation.png)

---

## 🔓 6. Understanding the Bypass

The vulnerability existed because the application treated access to the order-confirmation endpoint as sufficient evidence that the purchasing workflow had been completed.

However, reaching an order-confirmation endpoint does not prove that the user has:

- Successfully completed checkout.
- Satisfied the required payment conditions.
- Completed the preceding workflow stages.
- Established a valid order state.

The server should have verified these conditions before confirming the order.

Instead, the application accepted a direct request containing the `order-confirmed=true` parameter without adequately validating the preceding workflow state.

This allowed me to bypass the intended sequence and complete the lab objective.

### Normal vs. Exploited Workflow

**Expected workflow:**

```text
Add Product to Cart
        |
        v
View Cart
        |
        v
Checkout
        |
        v
Validate Payment and Order State
        |
        v
Order Confirmation
```

**Exploited workflow:**

```text
Add Product to Cart
        |
        v
View Cart
        |
        v
Skip Checkout
        |
        v
Directly Request Order Confirmation
        |
        v
Server Accepts Unexpected Workflow State
        |
        v
Lab Solved
```

---

## ✅ 7. Lab Completion

After submitting the direct order-confirmation request, the application displayed the successful lab completion message.

The screenshot below shows the completed lab state.

![Lab successfully completed](screenshots/lab_solved.png)

**Lab Status: Solved**

---

## 🧠 8. Root Cause Analysis

The root cause was insufficient server-side validation of the purchasing workflow.

The application implemented multiple stages for purchasing a product but failed to ensure that the required preceding stages had been successfully completed before allowing access to the final order-confirmation functionality.

The order-confirmation endpoint accepted a request containing `order-confirmed=true` without adequately validating whether a legitimate checkout operation had occurred.

The application effectively trusted a client-controlled request parameter instead of relying on verified server-side transaction state.

As a result, an attacker could skip the intended checkout stage and directly access the order-confirmation functionality.

### Core Developer Assumption

The application appeared to rely on the assumption:

> Users will always complete the checkout process before requesting order confirmation.

An attacker can violate this assumption by replaying requests and accessing endpoints in an unintended order.

---

## ⚠️ 9. Security Impact

Insufficient workflow validation can allow attackers to bypass important business operations.

Depending on the application and the affected workflow, potential impacts include:

- **Payment workflow bypass:** An attacker may reach later purchasing stages without completing the required payment process.
- **Unauthorized transaction completion:** Orders or other transactions may be processed without satisfying the required prerequisites.
- **Business logic manipulation:** Attackers may exploit inconsistencies between the application's expected workflow and its actual server-side state.
- **Financial loss:** Applications may suffer losses if products or services are delivered without valid payment authorization.

In this lab, the demonstrated weakness allowed the purchasing workflow to be bypassed and the lab objective to be completed.

---

## 🛡️ 10. Mitigation

To prevent this type of vulnerability:

1. **Validate workflow state on the server:** Every sensitive operation must verify that the required preceding stages have been completed.
2. **Do not trust client-controlled confirmation parameters:** Values such as `order-confirmed=true` should not independently establish that an order is valid.
3. **Validate payment status:** Before confirming an order, verify the associated transaction and payment state on the server.
4. **Enforce valid state transitions:** Only allow an order to move through legitimate states, such as pending, paid, and confirmed.
5. **Protect against request replay:** Ensure that previously observed requests cannot be reused to perform unintended or repeated transactions.
6. **Maintain transaction integrity:** Associate checkout, payment, and confirmation operations with a server-controlled transaction or order identifier.

---

## 💡 11. Key Learnings

- Applications must not assume that users will follow the intended sequence of events.
- Direct endpoint access can expose workflow validation weaknesses.
- Burp Proxy helps identify the normal sequence of HTTP requests.
- Burp Repeater allows individual requests to be replayed and submitted in an unexpected order.
- Query parameters supplied by clients should not be treated as proof that a business operation has been completed.
- Every sensitive operation must validate the current server-side application state.
- A successful HTTP response does not necessarily establish that the underlying business operation was performed securely.

### Final Takeaway

The most important lesson from this lab is that **an application must validate the current workflow state instead of assuming that users have completed previous steps**.

As a penetration tester, I should first understand the normal sequence of application requests and then deliberately challenge that sequence.

Skipping steps, replaying requests, and directly accessing later-stage endpoints can reveal whether the server genuinely enforces business rules or simply trusts the order in which the browser normally submits requests.

---

<p align="center">
  <b>Lab completed successfully — PortSwigger Web Security Academy</b>
</p>
