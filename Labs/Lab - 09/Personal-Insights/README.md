# Lab - 09: 

> [!NOTE]
> **Lab Information**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Apprentice
> - **Status:** Solved
> - **Tools:** Burp Suite, Burp Proxy

## Lab Objective

The objective of this lab was to purchase the **Lightweight "l33t" Leather Jacket**, which costs **$1337**, by exploiting a flaw in the application's coupon validation logic.

The application initially provided me with only $100 in store credit.

So, I had to investigate the discount functionality and find a way to reduce the purchase amount.

## My Approach

### 1. Initial Investigation

I started by logging into the application using the credentials provided by the lab.

After logging in, I noticed that the application displayed a message at the top of the page:

```text
New customers use code at checkout: NEWCUST5
```

This introduced the first coupon code:

```text
NEWCUST5
```

I added the Lightweight "l33t" Leather Jacket to my shopping cart and applied this coupon.

The application accepted the coupon and provided a $5 discount.

At this point, I had:

- Product price: $1337
- Store credit: $100
- Coupon discount: $5

The remaining amount was still much higher than my available store credit.

So, I started looking for other discount mechanisms available within the application.

### 2. Discovering Another Coupon

While exploring the homepage, I noticed a newsletter subscription option at the bottom of the page.

I decided to subscribe to the newsletter by entering my email address.

After submitting it, the application displayed a notification:

```text
Use coupon SIGNUP30 at checkout!
```

This introduced another coupon code:

```text
SIGNUP30
```

Unlike the previous coupon, this one provided a 30% discount.

Now I had two different coupon codes:

| Coupon | Discount |
|---|---|
| `NEWCUST5` | $5 |
| `SIGNUP30` | 30% |

This made me curious about how the application handled multiple discount codes.

### 3. My Initial Approach – Applying the Same Coupon Multiple Times

Initially, I approached this by checking whether the application had a validation flaw where the same coupon could be applied more than once.

I had already applied `NEWCUST5` to my cart.

So, I tried applying the same coupon again.

But the application rejected it and displayed:

```text
Coupon already applied
```

This showed that the application was correctly validating duplicate usage of an individual coupon.

However, I wanted to check something else.

**What happens if I use a different coupon instead of applying the same coupon again?**

I already had two coupon codes, so I decided to test how the application handled both of them together.

### 4. Identifying the Business Logic Flaw

I applied the second coupon, `SIGNUP30`, while `NEWCUST5` was already applied.

To my surprise, the application accepted the second coupon as well.

The shopping cart now displayed both coupons and their respective discounts.

The calculation was:

```text
Original price:       $1,337.00
SIGNUP30 discount:      -$401.10
NEWCUST5 discount:        -$5.00
--------------------------------
Final price:             $930.90
```

Now I understood something interesting.

The application was preventing me from applying the same coupon twice, but it was allowing me to combine two different coupons.

This was the point where I started investigating whether I could continue using both coupons alternatively.

### 5. Exploiting the Coupon Validation Logic

After confirming that both coupons could be applied together, I decided to test whether I could repeatedly alternate between them.

The application rejected a coupon if it had already been applied.

However, when I switched to the other coupon, the application accepted it.

So, I continued alternating between the two coupon codes.

The important observation was that the application was checking individual coupon usage but was not properly enforcing the overall restriction on combining different discounts.

As a result, I was able to accumulate multiple discount entries.

### Exploitation Flow

```text
Add the Lightweight "l33t" Leather Jacket
                 |
                 v
              Apply NEWCUST5
                 |
                 v
              Apply SIGNUP30
                 |
                 v
           Both coupons accepted
                 |
                 v
        Alternate between the codes
                 |
                 v
        Multiple discounts accumulate
                 |
                 v
           Total becomes $0.00
                 |
                 v
             Place the order
```

The important difference here was that I was not simply applying the same coupon repeatedly.

I was using two different coupon codes alternatively to bypass the application's intended discount restrictions.

### 6. Successful Exploitation

After continuing to alternate between the two coupon codes, I was able to reduce the total purchase amount to:

```text
$0.00
```

The application allowed me to complete the purchase even though my initial store credit was only $100.

The final order displayed multiple discount entries for both coupon codes.

The application displayed the following confirmation:

> Congratulations, you solved the lab!

> [!SUCCESS] Lab Solved
>
> Successfully exploited the coupon validation logic by alternating between two different discount codes and reducing the order total to $0.00.

**THE LAB WAS SOLVED**

---

## Understanding the Vulnerability

The interesting part of this lab was that the application was actually validating individual coupon usage correctly.

When I tried applying `NEWCUST5` again, the application rejected it.

But when I applied `SIGNUP30`, it accepted the coupon even though another discount was already active.

This means the application was checking whether an individual coupon had already been used, but it was not properly enforcing the business rules governing the combination of different coupons.

### What Went Wrong?

The application treated the two coupon codes independently.

It prevented duplicate usage of the same coupon, but it did not properly restrict the repeated combination of different coupons.

By alternating between `NEWCUST5` and `SIGNUP30`, I was able to exploit this inconsistent validation and accumulate multiple discounts.

### Root Cause

The root cause was insufficient enforcement of coupon-combination rules.

The application did not consistently validate the complete discount state of the order before accepting another coupon.

It is not enough to check whether the current coupon has already been applied. The application must also check whether applying another coupon is allowed under the overall business rules.

## Security Impact

Depending on the application's implementation, this type of vulnerability can result in:

- **Unauthorized Discount Stacking:** Customers may combine discounts that should not be used together.
- **Financial Loss:** Businesses may lose revenue because products are purchased below their intended prices.
- **Promotional Abuse:** Attackers may repeatedly exploit promotional campaigns.
- **Pricing Manipulation:** The final order amount may be reduced beyond the intended discount limits.

In this lab, I was able to exploit the coupon validation logic and purchase the target product with a final order total of $0.00.

## Mitigation

To prevent this type of vulnerability:

1. **Enforce Coupon Combination Rules:** Clearly define which coupons can and cannot be combined.
2. **Validate the Complete Discount State:** Before accepting another coupon, check all previously applied discounts.
3. **Recalculate Discounts Server-Side:** Never rely on client-side calculations or previously calculated discount values.
4. **Enforce Usage Restrictions:** Track coupon usage and prevent unauthorized repeated applications.
5. **Validate During Checkout:** Recheck coupon eligibility and the final order amount before completing the purchase.
6. **Use Atomic Transactions:** Ensure that applying discounts and completing an order cannot leave the transaction in an inconsistent state.

## My Key Learnings

This lab taught me that an application can correctly validate individual inputs while still having a business logic vulnerability.

Initially, I was checking whether the same coupon could be applied multiple times.

The application handled that correctly.

But after discovering another coupon, I started investigating how both coupons interacted with each other.

That eventually led me to the vulnerability.

A few important things I learned:

- Preventing duplicate coupon usage does not automatically prevent coupon stacking.
- Business logic vulnerabilities can appear when multiple legitimate features interact.
- Testing individual functionality is not enough. I should also investigate how different functionalities behave when used together.
- An application must enforce its business rules across the entire transaction.
- I should investigate how the application updates its state when different operations are performed repeatedly or in an unexpected order.

> [!IMPORTANT] Final Takeaway
>
> The most important thing I learned from this lab was that **correctly validating individual operations does not mean the overall business logic is secure.**
>
> Initially, I tried applying the same coupon multiple times, but the application rejected it.
>
> Instead of stopping there, I tried combining the two available coupon codes and observed how the application handled them together.
>
> This allowed me to identify the missing restriction and exploit the coupon stacking logic.
>
> As a penetration tester, I should not only test individual features but also investigate how multiple features interact with each other.
>
> Sometimes, the vulnerability exists in the interaction between two functionalities rather than in either functionality individually.

**THE LAB WAS SOLVED**
