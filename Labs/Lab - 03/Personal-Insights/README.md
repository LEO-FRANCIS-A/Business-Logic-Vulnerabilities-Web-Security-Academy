# Lab 03: Low-level logic flaw

> [!NOTE]
> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Practitioner
> - **Status:** Solved
> - **Tools:** Burp Suite, Burp Repeater, Burp Intruder

## 1. Lab Objective

The objective of this lab was to purchase the **Lightweight "l33t" Leather Jacket**, which cost $1,337.00.

However, the application initially provided me with only $100 in store credit.

My objective was to understand the purchasing workflow and identify a weakness that would allow me to purchase the expensive jacket within my available credit.

## 2. My Initial Approach

As usual, I started by understanding the normal purchasing workflow.

I initially purchased a product worth less than $100 to understand how the application processed shopping cart requests.

While inspecting the HTTP traffic using Burp Suite, I identified two important parameters:

- `productId`
- `quantity`

The `productId` parameter identified the product, while `quantity` controlled how many units were added to the shopping cart.

There wasn't anything particularly interesting about the product ID at that point.

However, I noticed that the quantity parameter was editable.

### Normal HTTP Request

The following screenshot shows the normal request generated when adding a product to the shopping cart.

The request body contained:

```
productId=4&redir=PRODUCT&quantity=1
```

I wanted to investigate whether modifying the quantity could expose a business logic flaw.

## 3. My First Experiment: Understanding Quantity Restrictions

Initially, I tried something similar to my previous lab.

I attempted to modify the quantity to negative values.

However, this time, the application didn't accept negative quantities.

I was initially confused because the technique that worked in the previous lab wasn't working here.

So I continued experimenting with the quantity parameter.

One interesting observation was that the application accepted quantities only up to `99`.

When I tried submitting a quantity of `100`, the request wasn't sent.

This made me realize that the application had a restriction on the quantity submitted in an individual request.

At this point, I started thinking about another possibility:

**What happens if I repeatedly send requests containing the maximum allowed quantity?**

Even though the application restricted individual requests, I wanted to understand whether it properly handled the accumulated quantity across multiple requests.

That became my next approach.

## 4. Exploitation Using Burp Suite Intruder

Instead of manually sending the same request repeatedly, I decided to automate the process using Burp Suite Intruder.

My objective was to repeatedly submit the maximum accepted quantity of `99` and observe how the application handled the accumulated values.

### 4.1 Configuring the Intruder Request

I sent the intercepted cart request to Burp Suite Intruder.

I modified the request body to:

```
productId=1&redir=PRODUCT&quantity=99
```

I selected the **Sniper** attack type.

For the payload configuration, I selected the following settings:

|Configuration|Value|
|---|---|
|Attack type|Sniper|
|Payload type|Null payloads|
|Payload generation|Continue indefinitely|
|Payload positions|No payload positions|

The interesting part here was the Null payload configuration.

Since I didn't want to change the request parameter between requests, I used Null payloads to repeatedly send the same request.

I configured the payload generation to continue indefinitely.

This allowed me to automate repeated submissions without manually sending each request.

### 4.2 Configuring the Resource Pool

Initially, Burp Intruder was configured to send up to 10 concurrent requests using its default resource pool.

However, I wanted the requests to be processed one at a time.

I created a custom resource pool and changed the maximum concurrent requests to `1`.

My configuration was:

|Setting|Value|
|---|---|
|Resource pool|Custom resource pool 1|
|Maximum concurrent requests|1|
|Delay between requests|Disabled|

I made this change because I wanted to observe the accumulated changes more consistently rather than having multiple requests processed concurrently.

### 4.3 Executing the Intruder Attack

After configuring the payload and resource pool, I started the Intruder attack.

Burp repeatedly submitted the following request:

```
POST /cart HTTP/2

productId=1&redir=PRODUCT&quantity=99
```

The application returned `302 Found` responses while processing the requests.

I allowed the attack to continue while monitoring the shopping cart.

My intention was to observe how the total changed as the application accumulated more quantities.

## 5. Discovering the Numeric Overflow

Initially, the application calculated the shopping cart total normally.

However, after approximately 160 repeated requests, I noticed something unexpected.

The total eventually reached a very large positive value:

```
$21,373,166.96
```

But immediately after that, the value changed into a negative amount:

```
-$21,373,166.96
```

This was a very interesting observation.

Although the application restricted the quantity in individual requests to 99, repeatedly submitting those requests caused the accumulated value to exceed the expected numeric range.

The purchasing calculation eventually produced an unexpected negative value.

This indicated a possible **numeric overflow** in the application's purchasing logic.

I realized that the application wasn't properly handling the accumulated quantity and its resulting financial calculations.

## 6. My Next Challenge: Bringing the Negative Total Closer to Zero

Discovering the negative total was only the first part of the exploitation.

I still couldn't complete the purchase because the total was negative.

My available store credit was $100, so I needed to bring the final cart total within the following range:

```
$0 < Final Total <= $100
```

I started experimenting with the number of repeated requests.

My objective was to understand how changing the number of requests affected the accumulated quantity and the resulting cart total.

### 6.1 Adjusting the Number of Requests

After experimenting with different request counts, I reduced the number of repeated requests to approximately 155 in a subsequent testing stage.

The shopping cart displayed:

```
-$724,538.96
```

This gave me another reference point for understanding how the accumulated value affected the final calculation.

I continued adjusting the number of requests to bring the negative total closer to zero.

### 6.2 Getting Closer to Zero

After further experimentation, I managed to reach a point where the shopping cart displayed:

```
-$1,221.96
```

This was an important stage.

The jacket was still present in my shopping cart, but the total was negative.

I needed to increase the total slightly so that it became positive and remained below my available $100 store credit.

I also had to be careful at this stage.

If I added too many requests or increased the total beyond $100, I would lose the opportunity to complete the purchase and would have to repeat the experimentation.

## 7. Adjusting the Final Amount Using Another Product

At this point, I had an interesting idea.

Instead of continuing to manipulate the jacket quantity, I could introduce another product to increase the overall cart total.

I selected another product called **Baby Minding Shoes**, which cost $54.73.

I added 23 units of this product.

The calculation was:

```
Baby Minding Shoes:

$54.73 × 23 = $1,258.79
```

My previous cart total was:

```
-$1,221.96
```

After adding the shoes:

```
-$1,221.96 + $1,258.79 = $36.83
```

This brought the final cart total to $36.83.

The application now displayed a positive amount within my available store credit.

### Final Shopping Cart

|Product|Price|Quantity|
|---|---|---|
|Lightweight "l33t" Leather Jacket|$1,337.00|32,123|
|Baby Minding Shoes|$54.73|23|

**Final cart total: $36.83**

## 8. Completing the Purchase

After successfully manipulating the cart total, I proceeded with the checkout process.

The application accepted the final amount because it was within my available store credit.

I clicked **Place order** and successfully completed the purchase.

The lab displayed the following confirmation:

> Congratulations, you solved the lab!

The objective was successfully completed.

## 9. Understanding the Root Cause

The main issue was improper handling of accumulated numeric values in the application's purchasing workflow.

The application restricted individual quantity submissions to a maximum of 99.

However, it didn't adequately handle the accumulated quantity across repeated requests.

By repeatedly submitting valid requests, I was able to increase the accumulated quantity until the application's purchasing calculations produced unexpected negative values.

This demonstrated a weakness in how the application handled numeric values and maintained its shopping cart state.

The important distinction is:

- The individual request passed the quantity restriction.
- The accumulated value eventually exceeded the expected numeric range.
- The resulting purchasing calculation produced an unexpected negative total.

The application should have validated not only individual requests but also the accumulated quantity and the resulting financial calculations.

## 10. What I Learned

### Individual Input Validation Is Not Enough

Initially, the application appeared to have a proper restriction because it accepted quantities only up to 99.

However, that restriction applied to individual requests.

It didn't adequately protect the accumulated shopping cart quantity.

This taught me that validating individual inputs doesn't automatically make the application's overall business logic secure.

### Repeated Requests Can Reveal Hidden Logic Flaws

I initially thought about modifying the quantity parameter directly.

But when that didn't work, I started thinking about how the application would behave if I repeatedly submitted the same valid request.

That change in approach helped me discover the vulnerability.

### Understanding Numeric Overflow

I learned how accumulated numeric values can produce unexpected results when an application doesn't properly handle their limits.

In this lab, the repeated requests eventually caused the purchasing calculation to produce negative values.

I should also distinguish between the observed behavior and the underlying implementation: I identified the overflow-like behavior from the cart calculations, but I didn't independently establish the exact numeric data type used by the application.

### Burp Intruder Is Useful Beyond Parameter Fuzzing

One interesting part of this experiment was using Burp Intruder to repeatedly submit an unchanged request.

The Null payload configuration was particularly useful because I didn't need to generate different parameter values.

I also learned how Resource Pools can control request concurrency.

Setting the maximum concurrent requests to `1` allowed me to send requests sequentially.

## 11. Security Lessons and Mitigation

Some important measures that could prevent this vulnerability:

1. **Validate Accumulated Quantities:** Enforce maximum quantities across the entire shopping cart, not just individual requests.
2. **Prevent Numeric Overflow:** Use appropriate numeric data types and validate arithmetic operations before processing them.
3. **Validate Financial Calculations:** Recalculate product subtotals and cart totals using trusted server-side values.
4. **Enforce Transaction Constraints:** Reject negative totals and invalid purchase amounts before checkout.
5. **Implement Request Abuse Prevention:** Monitor repeated requests and apply appropriate rate limiting.
6. **Validate Server-Side State:** Ensure that accumulated transaction state is validated whenever it changes.

## 12. My Key Takeaway

The biggest lesson from this lab was that **validating individual requests is not enough when an application maintains accumulated state**.

Initially, I thought the quantity restriction of 99 would prevent me from manipulating the purchasing process.

However, repeatedly submitting requests containing the maximum accepted quantity exposed another weakness.

The application failed to properly handle the accumulated values, eventually producing unexpected negative purchasing calculations.

By carefully experimenting with the number of requests and introducing another product, I managed to bring the final purchase amount within my available store credit.

This lab also taught me to think beyond individual HTTP requests and investigate how repeated operations affect the application's internal state.

> **Final concept to remember:** An application must validate not only individual user inputs but also the accumulated state and the results of financial calculations.

---

## Related Topics

- Business Logic Vulnerabilities
- Numeric Overflow
- Input Validation
- Parameter Tampering
- Burp Suite Intruder
- HTTP Request Manipulation
- Server-Side Validation

#PortSwigger #BusinessLogicVulnerabilities #NumericOverflow #BurpSuite #WebSecurity
