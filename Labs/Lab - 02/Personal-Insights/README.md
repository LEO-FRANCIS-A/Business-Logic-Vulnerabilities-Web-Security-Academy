
# Lab 02: High-level logic vulnerability

> [!NOTE]
> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Apprentice
> - **Status:** Solved
> - **Tool:** Burp Suite

## 1. What I Was Trying to Achieve

The objective of this lab was to purchase the **Lightweight "l33t" Leather Jacket** using the available store credit.

The application provided me with $100 in initial store credit.

The jacket cost $1337, which was significantly higher than my available balance.

My objective was to understand the purchasing workflow and identify a weakness that would allow me to purchase the jacket without exceeding my available credit.

## 2. My Initial Approach

As usual, I started by understanding the normal purchasing workflow.

Initially, I purchased a product worth approximately $10–$15 to understand how the application handled the shopping cart and checkout process.

While inspecting the HTTP traffic using Burp Suite, I examined the parameters being submitted by the application.

This time, I noticed something different.

Unlike my previous experiment, the product price was not available for client-side manipulation.

However, I noticed that the **quantity parameter was editable**.

Initially, I wondered:

_What is the actual vulnerability here? What can I achieve by changing the quantity?_

That question led me to experiment with negative values.

## 3. Identifying the Quantity Parameter

I intercepted the HTTP request generated when adding a product to the shopping cart.

The application sent the following request:

```
POST /cart HTTP/2
Content-Type: application/x-www-form-urlencoded

productId=1&redir=PRODUCT&quantity=1
```

The interesting parameter was:

```
quantity=1
```

Unlike the price parameter, the quantity parameter could be modified.

I sent the request to Burp Suite Repeater to experiment with different values.

## 4. My First Experiment: Negative Quantities

I initially wondered what would happen if I submitted a negative quantity instead of a normal positive value.

So, I modified the request.

**Original request:**

```
productId=1&redir=PRODUCT&quantity=1
```

**Modified request:**

```
productId=1&redir=PRODUCT&quantity=-10
```

I forwarded the modified request to the application.

The server returned:

```
HTTP/2 302 Found
Location: /product?productId=1
```

The interesting part was that the application accepted the request instead of rejecting the negative quantity.

This was my first important discovery.

The application was accepting negative product quantities without properly validating whether they made sense in a purchasing workflow.

## 5. Understanding the Actual Flaw

After confirming that negative quantities were accepted, I started thinking about how this could affect the final shopping cart calculation.

Consider the following:

```
Product Price: $1,337
Quantity: -1

Subtotal = 1337 × (-1)

Subtotal = -$1,337
```

Instead of increasing the shopping cart total, the negative quantity produces a negative subtotal.

This means that the negative subtotal can reduce the overall purchase amount.

That was the important business logic flaw.

However, I initially couldn't place the order because the total amount was negative.

The application only allowed me to complete the purchase when the final cart total was positive and within my available store credit.

So I needed another way to manipulate the total.

## 6. Exploiting Negative Quantities to Reduce the Cart Total

I decided to experiment with another product.

I selected the **Couple's Umbrella**, which cost $59.61.

My approach was to:

1. Add the expensive leather jacket with a quantity of `1`.
2. Add the Couple's Umbrella.
3. Modify the umbrella quantity to `-22`.
4. Allow the application to calculate the combined cart total.

The final shopping cart contained:

|Product|Price|Quantity|
|---|---|---|
|Lightweight "l33t" Leather Jacket|$1,337.00|1|
|Couple's Umbrella|$59.61|-22|

### Understanding the Calculation

The jacket subtotal:

```
$1,337.00 × 1 = $1,337.00
```

The umbrella subtotal:

```
$59.61 × -22 = -$1,311.42
```

The final cart total:

```
$1,337.00 - $1,311.42 = $25.58
```

By using a negative quantity for the cheaper product, I managed to reduce the overall cart total from $1,337.00 to $25.58.

This was exactly what I needed.

## 7. Completing the Purchase

After manipulating the cart, the application displayed the reduced total of $25.58.

Now the total was positive and within my available store credit.

I clicked **Place order**.

The application successfully processed the purchase.

The final confirmation displayed:

- **Product:** Lightweight "l33t" Leather Jacket
- **Jacket quantity:** 1
- **Order total:** $25.58
- **Remaining store credit:** $20.93
- **Order status:** Your order is on its way!

The application displayed:

> Congratulations, you solved the lab!

## 8. What I Understood

### Technically Valid Input vs Logically Valid Input

This was my biggest takeaway from the lab.

A negative number is a perfectly valid integer from a programming perspective.

However, a negative quantity doesn't make sense in a normal purchasing workflow.

The application accepted the value because it failed to enforce the actual business rules.

### Negative Subtotals Can Manipulate Financial Calculations

I learned that input validation isn't just about checking whether a value has the correct data type.

The application must also verify how that value affects its calculations.

In this case, negative quantities generated negative subtotals, which reduced the overall shopping cart amount.

### Business Logic Vulnerabilities Require Experimentation

Initially, I didn't understand what was wrong with the quantity parameter.

It was only after experimenting with negative values that I discovered the vulnerability.

This reinforced something I learned in the previous lab: I shouldn't restrict my testing to the normal application workflow.

I need to investigate what happens when unexpected but technically valid inputs are submitted.

## 9. Root Cause

The root cause was insufficient server-side validation of product quantities.

The application accepted negative integers without checking whether they were logically valid for a purchase.

As a result, negative quantities were incorporated into the financial calculations.

This allowed an attacker to manipulate the final cart total and purchase an expensive product for an unintended amount.

## 10. Security Lessons and Mitigation

Some important security measures to prevent this vulnerability:

1. **Enforce Positive Quantities:** Reject zero and negative product quantities on the server side.
2. **Server-Side Validation:** Never rely exclusively on frontend validation.
3. **Enforce Purchase Limits:** Validate minimum and maximum quantities for each product.
4. **Recalculate Cart Totals:** Calculate product subtotals and overall totals using validated values on the server.
5. **Validate Financial Calculations:** Reject unexpected negative subtotals and invalid transaction amounts.
6. **Enforce Business Rules:** Ensure that every submitted value makes sense within the application's purchasing workflow.

## 11. Key Takeaway

The biggest lesson from this lab is that **technically valid input doesn't necessarily mean logically valid input**.

Initially, I couldn't identify anything suspicious about the quantity parameter.

However, experimenting with negative values revealed that the application accepted inputs that violated its purchasing rules.

By combining a normal product quantity with a negative quantity for another product, I managed to manipulate the final shopping cart total and successfully purchase the expensive jacket.

This demonstrated how a simple validation failure in business logic can lead to financial exploitation.

> Never validate user input based only on its data type. Always validate whether the input makes sense according to the application's business rules.

#PortSwigger #BusinessLogicVulnerabilities #WebSecurity #BurpSuite #InputValidation
