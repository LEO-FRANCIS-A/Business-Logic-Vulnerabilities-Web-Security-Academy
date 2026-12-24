# Lab 03: Low-level logic flaw

<p align="center">
  <img src="https://img.shields.io/badge/Difficulty-Practitioner-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Category-Business%20Logic%20Vulnerability-blue?style=for-the-badge">
</p>

## 📌 Lab Overview

This lab demonstrates a low-level business logic vulnerability involving improper handling of accumulated numeric values in an application's purchasing workflow.

The application restricts the quantity submitted in an individual request to a maximum of 99. However, it does not adequately handle the cumulative effect of repeatedly submitting these requests.

By leveraging **Burp Suite Intruder**, I repeatedly submitted requests containing the maximum allowed quantity until the application's purchasing calculations produced negative values due to numeric overflow.

I then experimented with the resulting cart total and introduced another product to bring the final purchase amount within the available store credit.

### 🎯 Lab Objective

Purchase the **Lightweight "l33t" Leather Jacket** by exploiting the low-level logic flaw.

**Credentials:**

| Username | Password |
|---|---|
| `wiener` | `peter` |

---

## 🔍 1. Initial Investigation

I started by logging into the application using the provided credentials.

I identified the Lightweight "l33t" Leather Jacket, priced at **$1,337.00**, while my available store credit was only **$100.00**.

I added the product to the shopping cart and inspected the HTTP request responsible for adding products.

### Identifying the Cart Request

The application generated the following POST request:

```http
POST /cart HTTP/2
Content-Type: application/x-www-form-urlencoded

productId=4&redir=PRODUCT&quantity=1
```

The important parameter was:

```http
quantity=1
```

This parameter controlled the number of products added to the shopping cart.

### Original HTTP Request

The following screenshot shows the normal cart request intercepted using Burp Suite.

![Original HTTP request](screenshots/benign_request.png)

I initially tested the quantity parameter using Burp Repeater.

I discovered that the application restricted the quantity submitted in an individual request to a maximum of **99**.

Submitting a three-digit quantity was not accepted.

This meant that directly manipulating the quantity parameter was insufficient. I needed to investigate whether repeatedly submitting the maximum allowed quantity would affect the application's accumulated cart quantity.

---

## ⚔️ 2. Exploitation Using Burp Suite Intruder

Instead of manually submitting the same request repeatedly, I decided to automate the process using **Burp Suite Intruder**.

My objective was to continuously submit the maximum accepted quantity of 99 and observe how the application handled the accumulated value.

### Step 1: Configure the Intruder Request

I sent the intercepted cart request to Burp Intruder.

The modified request body contained:

```http
productId=1&redir=PRODUCT&quantity=99
```

I selected the **Sniper** attack type.

For the payload configuration, I selected:

| Configuration | Value |
|---|---|
| Payload Type | Null payloads |
| Payload Generation | Continue indefinitely |
| Payload Positions | No payload positions |

The Null payload configuration allowed Intruder to repeatedly send the same request without modifying the request body.

### Intruder Payload Configuration

![Burp Intruder payload configuration before starting the attack](screenshots/intruder_initial.png)

### Step 2: Configure the Resource Pool

By default, Burp Intruder was configured to send up to 10 concurrent requests using the default resource pool.

However, I wanted the requests to be processed one at a time so that I could observe the changes in the cart more consistently.

I created a custom resource pool with the following configuration:

| Setting | Value |
|---|---|
| Resource Pool | Custom resource pool 1 |
| Maximum Concurrent Requests | 1 |
| Delay Between Requests | Disabled |

Setting the maximum concurrent requests to `1` ensured that Intruder sent requests sequentially rather than processing multiple requests concurrently.

### Resource Pool Configuration

![Burp Suite custom resource pool configuration](screenshots/resource_pool.png)

### Step 3: Execute the Intruder Attack

After configuring the payload and resource pool, I started the attack.

Burp Intruder repeatedly submitted the following request:

```http
POST /cart HTTP/2

productId=1&redir=PRODUCT&quantity=99
```

The application responded with HTTP `302 Found` responses, indicating that the requests were being processed and redirected.

I allowed the attack to continue while monitoring the accumulated quantity and the resulting cart calculations.

### Intruder Attack in Progress

![Burp Intruder attack results](screenshots/intruder_attack.png)

---

## 📉 3. Observing the Numeric Overflow

As the requests continued, the accumulated product quantity increased.

Initially, the application calculated the cart total normally.

However, after enough repeated requests, the accumulated numeric value exceeded the application's expected range.

This caused the purchasing calculation to overflow, resulting in an unexpected negative cart total.

### Negative Total After Repeated Requests

After approximately 160 repeated requests, the application started displaying a negative cart total.

The following screenshot captures the resulting behaviour:

![Cart displaying a negative total after repeated requests](screenshots/after_reaching_max_it_turns_to_negative.png)

The displayed total was:

```text
-$21,373,166.96
```

This was the first major indication that the application's accumulated quantity and purchasing calculations were not being handled correctly.

**Observation:** Although individual requests were restricted to a quantity of 99, repeatedly submitting those requests allowed the accumulated value to exceed the expected numeric range.

---

## 🧮 4. Fine-Tuning the Cart Total

Generating a negative total was only the first part of the exploitation.

The application provided $100 in store credit, meaning I needed to manipulate the final cart total so that it was:

```text
$0 < Final Total <= $100
```

A very large negative total was not sufficient to complete the purchase.

I therefore continued experimenting with the number of repeated requests.

### Step 1: Adjust the Number of Requests

I continued testing different request counts to understand how the accumulated quantity affected the resulting cart total.

After approximately 155 requests in a subsequent testing stage, the cart displayed:

```text
-$724,538.96
```

### Cart After 155 Repeated Requests

![Cart after 155 repeated requests](screenshots/after_155_times.png)

This gave me another reference point for understanding how the total changed as more requests were submitted.

I continued adjusting the request count to bring the negative value closer to zero.

### Step 2: Bring the Total Closer to Zero

After further adjustments, I reached a point where the cart displayed:

```text
-$1,221.96
```

### Cart Near Zero

![Cart displaying a negative total close to zero](screenshots/it's_near_0.png)

At this stage, the jacket was still present in the cart.

However, the total remained negative.

I needed to increase the cart total without introducing another excessively large value.

---

## 🛒 5. Adjusting the Total Using Another Product

To bring the final purchase amount within the available store credit, I introduced another product into the shopping cart.

I selected **Baby Minding Shoes**, priced at $54.73.

I added 23 units of this product.

This increased the cart total and brought it within the available $100 store credit.

### Final Shopping Cart

![Final shopping cart with the jacket and Baby Minding Shoes](screenshots/under_100.png)

The final cart contained:

| Product | Price | Quantity |
|---|---:|---:|
| Lightweight "l33t" Leather Jacket | $1,337.00 | 32,123 |
| Baby Minding Shoes | $54.73 | 23 |

**Final Cart Total: $36.83**

The application now displayed a valid positive purchase amount within the available store credit.

---

## ✅ 6. Completing the Purchase

After successfully manipulating the cart total, I proceeded with the checkout process.

The application accepted the final amount because it was within the available store credit.

I placed the order successfully.

The application confirmed the purchase, and the lab displayed:

**Congratulations, you solved the lab!**

The lab was successfully completed.

---

## 🔬 7. Root Cause Analysis

The root cause of this vulnerability was improper handling of accumulated numeric values in the application's purchasing workflow.

Although the application restricted individual quantity submissions to a maximum of 99, it failed to adequately validate the accumulated quantity across repeated requests.

As a result, the accumulated value exceeded the expected numeric range and caused an overflow in the purchasing calculations.

The application should have enforced appropriate limits on the accumulated quantity and validated the resulting financial calculations before processing the transaction.

---

## 💥 8. Security Impact

If this vulnerability existed in a real-world e-commerce application, an attacker could potentially:

- Manipulate accumulated product quantities.
- Trigger numeric overflow in purchasing calculations.
- Generate unintended negative cart totals.
- Bypass financial restrictions.
- Purchase expensive products for unintended amounts.
- Cause financial losses to the business.

The actual impact would depend on the application's numeric handling and transaction validation mechanisms.

---

## 🛡️ 9. Mitigation

Recommended security measures include:

1. **Validate accumulated quantities:** Enforce maximum product quantities across the entire shopping cart, not just individual requests.

2. **Prevent numeric overflow:** Use appropriate numeric data types and validate arithmetic operations before processing them.

3. **Validate financial calculations:** Recalculate product subtotals and cart totals using trusted server-side values.

4. **Enforce transaction constraints:** Reject negative totals and invalid purchase amounts before checkout.

5. **Implement request abuse prevention:** Monitor repeated requests and apply appropriate rate limiting.

6. **Validate server-side state:** Never rely exclusively on individual request validation when the application maintains accumulated transaction state.

---

## 💡 10. Key Learnings

- Restricting individual input values does not guarantee that accumulated values are safe.
- Repeated valid requests can expose weaknesses in application state management.
- Numeric overflow can result in unexpected negative financial calculations.
- Burp Intruder can automate repeated HTTP requests.
- Null payloads can be used to repeatedly submit an unchanged request.
- Resource pools help control request concurrency.
- Shopping cart calculations must be validated on the server side.
- Financial transactions must be protected against unexpected numeric values.

---

## 📝 11. Final Takeaway

This lab demonstrated how a seemingly reasonable input restriction can become ineffective when the application fails to validate accumulated values.

The application restricted individual quantity submissions to 99, but repeatedly submitting valid requests allowed the accumulated quantity to exceed the expected numeric range.

This eventually caused the purchasing calculations to produce negative values.

By carefully adjusting the accumulated quantity and introducing another product, I was able to bring the final purchase amount within my available store credit and successfully purchase the Lightweight "l33t" Leather Jacket.

**The key lesson: Validating individual requests is not enough. Applications must also validate accumulated state and protect financial calculations against numeric overflow.**

---

## 📚 Related Concepts

- [What Are Business Logic Vulnerabilities?](../../Concepts/01-What-Are-Business-Logic-Vulnerabilities.md)
- [How Do Business Logic Vulnerabilities Arise?](../../Concepts/02-How-Do-Business-Logic-Vulnerabilities-Arise.md)
- [Impact of Business Logic Vulnerabilities](../../Concepts/03-Impact-of-Business-Logic-Vulnerabilities.md)
- [How to Prevent Business Logic Vulnerabilities](../../Concepts/04-How-to-Prevent-Business-Logic-Vulnerabilities.md)

---

<p align="center">
  <b>Understand the logic. Identify the flaw. Challenge the assumptions. Secure the application.</b>
</p>
