# Lab 09: Flawed enforcement of business rules

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/Difficulty-Apprentice-green?style=for-the-badge" alt="Difficulty">
  <img src="https://img.shields.io/badge/Status-Solved-success?style=for-the-badge" alt="Status">
</p>

## 📌 Lab Overview

This lab demonstrates a business logic vulnerability in the application's coupon and discount functionality.

The application provides different discount codes to customers. One coupon is offered to new customers during the login or registration process, while another coupon is provided after subscribing to the newsletter.

Although the application prevents the same coupon code from being applied more than once, it does not properly enforce the business rule governing the combination of different discount codes.

By exploiting this inconsistency, I was able to apply multiple discount codes and reduce the total purchase amount to zero.

### 🎯 Lab Objective

Purchase the **Lightweight "l33t" Leather Jacket**, priced at **$1,337**, by exploiting the flawed enforcement of coupon business rules.

### 🔑 Initial Credentials

| Field | Value |
|---|---|
| Username | `wiener` |
| Password | `peter` |
| Initial Store Credit | `$100` |
| Target Product | Lightweight "l33t" Leather Jacket |
| Product Price | `$1,337` |

---

## 🔍 1. Initial Investigation

I started by logging into the application using the provided credentials.

After logging in, I noticed that the application offered a discount coupon for new customers:

```text
NEWCUST5
```

This coupon provided a **$5 discount** during checkout.

I added the Lightweight "l33t" Leather Jacket to my shopping cart and applied the coupon to understand how the discount functionality worked.

The application accepted the coupon and reduced the total purchase amount by $5.

![New customer coupon applied](screenshots/newcust5.png)

### Observed Behavior

- The application accepted the `NEWCUST5` coupon.
- A $5 discount was applied to the cart.
- The remaining purchase amount was still far beyond my available store credit.

At this point, I started looking for other discount mechanisms available within the application.

---

## 🔍 2. Discovering Another Discount Mechanism

While exploring the homepage, I noticed a newsletter subscription option at the bottom of the page.

I entered my email address to subscribe to the newsletter.

After submitting the email address, the application displayed a notification:

```text
Use coupon SIGNUP30 at checkout!
```

This introduced another discount code:

```text
SIGNUP30
```

Unlike the first coupon, this code provided a **30% discount**.

![Newsletter signup and coupon notification](screenshots/signup.png)

The application also displayed a notification on the shopping page informing users that new customers could use the `NEWCUST5` coupon.

![New customer coupon notification](screenshots/new_customers_code.png)

### My Observation

Now I had two different coupon codes:

| Coupon | Discount |
|---|---:|
| `NEWCUST5` | $5 |
| `SIGNUP30` | 30% |

This raised an important question:

**Does the application allow customers to combine multiple discount codes, or does it enforce a restriction on coupon stacking?**

---

## 🧪 3. Testing Coupon Validation

Before attempting to combine both coupons, I tested whether the application allowed the same coupon to be applied repeatedly.

I had already applied `NEWCUST5` to the cart. I attempted to apply the same coupon again.

The application rejected the request and displayed:

```text
Coupon already applied
```

![Application rejecting duplicate coupon](screenshots/already_applied.png)

### Observation

The application correctly prevented the same coupon from being applied repeatedly.

However, this only demonstrated that duplicate usage of an individual coupon was restricted.

It did not establish whether the application enforced a broader restriction on combining different coupon codes.

I therefore tested the interaction between the two available coupons.

---

## 🔬 4. Identifying the Business Logic Flaw

I applied the second coupon, `SIGNUP30`, while the first coupon, `NEWCUST5`, was already active.

To my surprise, the application accepted both discount codes.

The cart displayed both coupons and their corresponding reductions.

![Both coupon codes applied to the cart](screenshots/can_use_both.png)

### Observed Calculation

The jacket price was:

```text
$1,337.00
```

The `SIGNUP30` coupon applied a 30% discount:

```text
$1,337 × 30 / 100 = $401.10
```

The `NEWCUST5` coupon applied another $5 discount.

Therefore:

```text
Original price:       $1,337.00
SIGNUP30 discount:      -$401.10
NEWCUST5 discount:        -$5.00
--------------------------------
Final price:             $930.90
```

The application successfully accepted both coupons.

### Root of the Vulnerability

The application validated whether an individual coupon had already been applied, but did not properly enforce the business rule governing the combined use of different coupons.

This indicated inconsistent enforcement of discount restrictions.

---

## ⚔️ 5. Exploiting the Coupon Stacking Logic

After confirming that both coupons could be used together, I investigated whether I could continue applying different coupon codes in an alternating sequence.

The important observation was that the application rejected the reuse of the same coupon code, but allowed the other coupon to be applied.

This created an opportunity to repeatedly alternate between the available discount codes.

The application did not properly enforce a global restriction on the number or combination of discounts applied to the same order.

As a result, I was able to accumulate multiple discount entries.

![Applying multiple coupon codes](screenshots/using_two_codes.png)

### Exploitation Flow

```text
Add the Lightweight l33t Leather Jacket
                 |
                 v
          Apply NEWCUST5
                 |
                 v
          Apply SIGNUP30
                 |
                 v
       Both coupons are accepted
                 |
                 v
       Alternate between the codes
                 |
                 v
       Multiple discounts accumulate
                 |
                 v
       Order total reduced to $0.00
                 |
                 v
          Complete the purchase
```

The important distinction is that I was not simply submitting the same coupon repeatedly.

I was exploiting the application's inconsistent validation when different coupon codes were combined.

---

## ✅ 6. Successful Exploitation

After exploiting the coupon stacking behavior, I successfully reduced the total purchase amount to:

```text
$0.00
```

The application confirmed the order and displayed the purchased products along with the accumulated discount entries.

The final order contained multiple discount entries for the two coupon codes, demonstrating that the application had failed to enforce the intended coupon-combination restrictions.

![Final order with multiple coupon discounts](screenshots/using_two_codes.png)

The lab displayed the success notification:

```text
Congratulations, you solved the lab!
```

---

## 🧠 7. Understanding the Vulnerability

### What went wrong?

The application implemented validation for individual coupon codes but did not adequately enforce the overall business rules governing discount combinations.

The application appeared to assume that preventing duplicate use of an individual coupon was sufficient to prevent coupon abuse.

However, an attacker could use multiple legitimate coupon codes in an unexpected sequence to bypass the intended discount restrictions.

### Root Cause

The root cause was insufficient server-side enforcement of coupon-combination rules.

The application did not consistently validate the complete discount state of the order before accepting additional discounts.

### Security Impact

Depending on the business rules and implementation, this type of vulnerability can result in:

- Unauthorized stacking of promotional discounts.
- Orders being purchased below their intended price.
- Financial losses for the business.
- Abuse of promotional campaigns.
- Manipulation of pricing and checkout workflows.

---

## 🛡️ 8. Recommended Mitigation

To prevent this type of vulnerability, developers should implement consistent server-side validation of coupon eligibility and discount combinations.

Recommended security measures:

1. **Enforce coupon-combination rules:** Explicitly define which coupons can and cannot be combined.
2. **Validate the complete discount state:** Check all previously applied discounts before accepting another coupon.
3. **Recalculate discounts server-side:** Never rely on client-side calculations or previously calculated discount values.
4. **Enforce usage restrictions:** Track coupon usage and prevent unauthorized repeated applications.
5. **Validate during checkout:** Recheck coupon eligibility and the final order amount before completing the purchase.
6. **Use atomic transaction handling:** Ensure that discount application and order completion cannot leave the order in an inconsistent state.

---

## 📚 9. Key Learnings

- A validation mechanism can work correctly for individual inputs while still failing at the business-rule level.
- Preventing duplicate coupon usage does not automatically prevent coupon stacking.
- Business logic vulnerabilities often appear when multiple legitimate features interact.
- Testing individual functionality is not enough; the interaction between features must also be examined.
- Attackers should investigate how application state changes when different operations are combined.
- The final server-side transaction state is more important than what the UI initially displays.

---

## 🏁 Final Takeaway

This lab demonstrated how an application can correctly validate individual coupon codes but still contain a business logic vulnerability in the way multiple discounts are handled.

The key to solving the lab was not discovering an invalid coupon or bypassing the validation of a single code. Instead, it was understanding the application's discounting workflow and identifying the missing restriction on combining different promotional codes.

**A secure application must enforce business rules across the entire transaction, not just validate each operation independently.**

<p align="center">
  <b>Lab Status: SOLVED</b><br>
  <i>PortSwigger Web Security Academy — Business Logic Vulnerabilities</i>
</p>
