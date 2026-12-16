# Lab 03: Low-level logic flaw

<p align="center">
  <img src="https://img.shields.io/badge/Difficulty-Practitioner-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Category-Business%20Logic%20Vulnerability-blue?style=for-the-badge">
</p>

## 📌 Lab Overview

This lab demonstrates a low-level business logic vulnerability caused by improper handling of numeric values in an application's purchasing workflow.

The application allows users to modify product quantities, but it restricts the quantity submitted in an individual request to a maximum of 99.

However, this restriction does not adequately protect the application against repeated requests.

By repeatedly submitting requests with a quantity of 99 using **Burp Suite Intruder**, I was able to push the accumulated quantity beyond its expected numeric range.

Eventually, the application started calculating negative cart totals.

By manipulating the resulting cart total and adding another product, I was able to bring the final purchase amount within my available store credit.

### 🎯 Lab Objective

Purchase the **Lightweight "l33t" Leather Jacket** by exploiting the low-level logic flaw in the application's purchasing workflow.

**Credentials:**

| Username | Password |
|---|---|
| `wiener` | `peter` |

---

## 🧠 1. Understanding the Vulnerability

The application allows users to add products to their shopping cart by submitting a quantity parameter.

However, it restricts the quantity submitted in an individual request to a maximum of 99.

Initially, this restriction appears reasonable because users cannot directly submit extremely large quantities through a single request.

However, the application fails to properly handle the cumulative effect of repeated requests.

By repeatedly submitting the maximum allowed quantity, it is possible to push the accumulated value beyond the expected numeric range.

This eventually causes an overflow, resulting in unexpected negative values in the application's purchasing calculations.

### What Makes This Different?

In a normal quantity manipulation vulnerability, an attacker submits an invalid quantity directly, such as `-10`.

In this lab, the application restricts individual quantity values.

Instead, the vulnerability is exploited by repeatedly submitting valid quantities until the accumulated value exceeds the application's numeric limits.

---

## 🔍 2. Initial Investigation

I started by logging into the application using the provided credentials.

I navigated to the product catalog and identified the Lightweight "l33t" Leather Jacket.

The jacket was priced at **$1,337.00**, while my available store credit was only **$100.00**.

I added the jacket to the shopping cart and inspected the quantity functionality.

### Initial Observations

- The product quantity could be modified through the cart functionality.
- The application accepted quantity values up to 99 in an individual request.
- Three-digit quantities were not accepted.
- Directly submitting a quantity greater than 99 was not a viable approach.

This suggested that the application enforced a per-request quantity restriction.

However, I wanted to investigate whether the application also enforced a maximum accumulated quantity.

---

## ⚔️ 3. Identifying the Vulnerable Parameter

I intercepted the cart request using Burp Suite.

The application used the following POST request:

```http
POST /cart HTTP/2
Content-Type: application/x-www-form-urlencoded

productId=4&redir=PRODUCT&quantity=1
```

The important parameter was:

```http
quantity=1
```

This parameter controls the number of units added to the shopping cart.

### 📸 Original HTTP Request

![Original cart request](screenshots/benign_request.png)

I sent the request to Burp Repeater and confirmed that the quantity could be modified.

I then tested the maximum quantity accepted by the application.

The following screenshot shows the cart containing a large quantity of the jacket.

### 📸 Maximum Quantity

![Maximum quantity in shopping cart](screenshots/under_100.png)

> **Observation:** The application restricted the quantity submitted in an individual request, but I needed to investigate whether repeated requests could bypass this restriction.

---

## 🚀 4. Exploitation Using Burp Intruder

Since the application accepted a maximum quantity of 99 per request, I decided to automate repeated requests using **Burp Suite Intruder**.

Instead of manually sending the same request hundreds of times, I configured Intruder to repeatedly submit the maximum allowed quantity.

### Step 1: Configure the Intruder Request

I sent the intercepted cart request to Burp Intruder.

The request body contained:

```http
productId=1&redir=PRODUCT&quantity=99
```

I selected the **Sniper** attack type.

For the payload configuration, I selected:

- **Payload type:** Null payloads
- **Payload generation:** Continue indefinitely

This configuration allowed Burp Intruder to repeatedly send the same request without modifying its contents.

### 📸 Initial Intruder Configuration

![Burp Intruder initial configuration](screenshots/intruder_initial.png)

### Step 2: Configure the Resource Pool

I configured a custom resource pool to control how the requests were executed.

The important configuration was:

| Setting | Value |
|---|---|
| Resource Pool | Custom resource pool 1 |
| Maximum Concurrent Requests | 1 |
| Delay Between Requests | Disabled |

I set the maximum concurrent requests to `1` to ensure that the requests were processed sequentially.

This made it easier to observe how repeated requests affected the shopping cart.

### 📸 Resource Pool Configuration

![Burp Intruder resource pool configuration](screenshots/resource_pool.png)

### Step 3: Start the Intruder Attack

After configuring the request and resource pool, I started the Intruder attack.

Burp Intruder continuously submitted the request with:

```http
quantity=99
```

The application responded to the requests with HTTP `302 Found` responses.

The requests were accepted, and the shopping cart quantity continued to change.

### 📸 Intruder Attack Results

![Burp Intruder attack results](screenshots/intruder_attack.png)

---

## 📉 5. Observing the Numeric Overflow

As the requests continued, I monitored the shopping cart to observe how the accumulated quantity affected the total price.

Initially, the cart displayed positive values.

However, after enough repeated requests, the calculated total eventually became negative.

This was the important observation.

The application was no longer handling the accumulated quantity correctly, and the resulting financial calculation was producing unintended values.

### Observed Progression

| Stage | Observation |
|---|---|
| Initial requests | Quantity increased normally. |
| Repeated requests | Accumulated quantity continued increasing. |
| Near the numeric limit | Cart calculations approached unexpected values. |
| Overflow | The calculated cart total became negative. |
| Further testing | The negative total continued changing as more requests were processed. |

### 📸 Cart Near the Numeric Limit

![Cart approaching the numeric limit](screenshots/it's_near_0.png)

After continuing the repeated requests, the cart eventually displayed a negative total.

### 📸 Negative Total After Repeated Requests

![Cart displaying a negative total](screenshots/after_reaching_max_it_turns_to_negative.png)

At this stage, the cart displayed a negative total of approximately:

```text
-$21,373,166.96
```

This demonstrated that the application was not correctly handling the accumulated numeric value.

> **Finding:** The application accepted repeated quantity updates without properly enforcing an upper bound on the accumulated cart quantity. The resulting numeric overflow affected the purchasing calculations.

---

## 🧮 6. Bringing the Total Within the Available Credit

After successfully producing a negative cart total, I needed to adjust the amount to satisfy the lab objective.

The application provided an initial store credit of $100.

However, the checkout process required the final purchase amount to be within the available credit.

The negative total alone was not sufficient because the application would not accept an invalid negative purchase amount.

I therefore needed to bring the total into the range:

```text
$0 < Final Total < $100
```

### Step 1: Adjust the Existing Quantity

I continued experimenting with the number of repeated requests.

I observed how the cart total changed as the accumulated quantity changed.

After approximately 155 repeated requests in one of my testing stages, the cart displayed:

```text
-$724,538.96
```

I used the observed cart values to estimate how many additional requests were required to bring the total closer to zero.

### 📸 Cart After 155 Repeated Requests

![Cart after 155 repeated requests](screenshots/after_155_times.png)

### Step 2: Add Another Product

Once the jacket's cart calculation had been manipulated, I added another product to adjust the final purchase amount.

I used **Baby Minding Shoes**, priced at $54.73.

By adding multiple units of this product, I was able to increase the cart total.

The objective was to bring the final amount into the available store credit without losing the jacket from the cart.

### 📸 Adjusting the Cart Total

![Final cart total within the available credit](screenshots/under_100.png)

The final cart displayed:

| Product | Price | Quantity |
|---|---:|---:|
| Lightweight "l33t" Leather Jacket | $1,337.00 | 32,123 |
| Baby Minding Shoes | $54.73 | 23 |

**Final Cart Total: $36.83**

The amount was now within my available $100 store credit.

---

## 🛒 7. Completing the Purchase

After successfully manipulating the cart total, I proceeded with the checkout process.

The application accepted the final amount because it was within the available store credit.

I placed the order successfully.

The application confirmed the purchase and displayed the successful lab completion message.

> **Congratulations! The lab was successfully solved.**

---

## 🔄 8. Complete Exploitation Flow

The overall attack can be understood through the following sequence:

```text
Attacker logs into the application
              |
              v
      Identifies the quantity parameter
              |
              v
      Discovers the maximum quantity of 99
              |
              v
      Intercepts the POST /cart request
              |
              v
      Sends the request to Burp Intruder
              |
              v
      Configures Null Payloads
              |
              v
      Repeatedly submits quantity=99
              |
              v
      Accumulated quantity exceeds
      the expected numeric range
              |
              v
      Numeric overflow occurs
              |
              v
      Cart calculation becomes negative
              |
              v
      Adjusts the cart using another product
              |
              v
      Final total becomes $36.83
              |
              v
      Places the order successfully
              |
              v
            LAB SOLVED
```

---

## 🔬 9. Root Cause Analysis

The root cause of this vulnerability is improper handling of accumulated numeric values in the application's purchasing workflow.

Although the application restricts the quantity submitted in an individual request, it does not adequately enforce a maximum accumulated quantity.

Repeated requests allow the accumulated value to exceed the expected numeric range.

This results in numeric overflow, which affects the application's cart calculations and produces unintended negative totals.

The application should enforce quantity limits across the entire cart, rather than validating only individual requests.

---

## 💥 10. Security Impact

If this vulnerability existed in a real-world e-commerce application, an attacker could potentially:

- Manipulate accumulated product quantities.
- Trigger numeric overflow in purchasing calculations.
- Generate unintended negative cart totals.
- Bypass financial restrictions.
- Purchase expensive products for unintended amounts.
- Cause financial losses to the business.

The actual impact would depend on the application's numeric handling, transaction processing, and additional validation mechanisms.

---

## 🛡️ 11. Mitigation

Recommended security measures include:

1. **Enforce Maximum Accumulated Quantities:** Validate the total quantity of each product in the cart, not just the quantity submitted in an individual request.

2. **Use Appropriate Numeric Data Types:** Select numeric types with sufficient range for the application's requirements.

3. **Prevent Integer Overflow:** Check arithmetic operations before processing them and reject values that exceed supported numeric limits.

4. **Validate Cart Totals:** Recalculate product subtotals and the overall cart total using trusted server-side values.

5. **Enforce Transaction Constraints:** Reject negative totals and invalid purchase amounts before checkout.

6. **Implement Abuse Prevention:** Monitor repeated requests and apply appropriate rate limiting where necessary.

> **Important:** Restricting the quantity in a single HTTP request is not sufficient. The application must also validate the accumulated state and all resulting financial calculations.

---

## 💡 12. Key Learnings

- A per-request quantity restriction does not guarantee that the accumulated quantity is safe.
- Repeated valid requests can expose weaknesses in application state management.
- Numeric overflow can produce unexpected negative values.
- Burp Intruder can automate repeated HTTP requests.
- Resource pools can control request concurrency.
- Null payloads can be used to repeatedly submit an unchanged request.
- Shopping cart calculations must be validated on the server side.
- Financial calculations should never rely on unchecked user-controlled values.

---

## 📝 13. Final Takeaway

This lab demonstrated how a low-level logic flaw can emerge from improper handling of accumulated numeric values.

The application restricted individual quantity submissions to 99, but repeated requests allowed the accumulated quantity to exceed the expected numeric range.

This eventually caused the cart calculations to produce negative values.

By manipulating the resulting cart total and adding another product, I was able to bring the purchase amount within my available store credit and successfully complete the order.

**The key lesson: Validating individual requests is not enough. Always validate accumulated application state and protect financial calculations against numeric overflow.**

---

## 📚 Related Concepts

- [What Are Business Logic Vulnerabilities?](../../Concepts/01-What-Are-Business-Logic-Vulnerabilities.md)
- [How Do Business Logic Vulnerabilities Arise?](../../Concepts/02-How-Do-Business-Logic-Vulnerabilities-Arise.md)
- [Impact of Business Logic Vulnerabilities](../../Concepts/03-Impact-of-Business-Logic-Vulnerabilities.md)
- [How to Prevent Business Logic Vulnerabilities](../../Concepts/04-How-to-Prevent-Business-Logic-Vulnerabilities.md)

---

## 🏷️ Tags

`Business Logic` `Low-level Logic Flaw` `Numeric Overflow` `Integer Overflow` `Burp Suite` `Burp Intruder` `Input Validation` `Web Security` `PortSwigger`
