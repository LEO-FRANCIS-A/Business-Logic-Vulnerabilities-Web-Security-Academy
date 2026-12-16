# Lab 01: Excessive Trust in Client-Side Controls

> [!NOTE]
> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Apprentice
> - **Status:** Solved
> - **Tool:** Burp Suite

## 1. What I Was Trying to Achieve

The objective of this lab was to purchase the expensive **Lightweight "l33t" Leather Jacket** using the available store credit.

Initially, the application provided me with $100 in store credit.

The jacket was priced at $1337, which was significantly higher than my available balance.

My objective was to understand the purchasing workflow and identify whether there was any weakness that would allow me to purchase the jacket within my available credit.

## 2. My Initial Approach

I initially approached the application like a normal user.

Instead of immediately looking for vulnerabilities, **I explored the purchasing workflow**.

My first step was to purchase an ordinary product worth approximately $20–$30.

I wanted to understand how the application handled:

- Adding products to the cart.
- Processing product prices.
- Managing quantities.
- Completing purchases.
- Updating the available store credit.

Everything appeared to work normally.

I couldn't identify any obvious vulnerability during the normal purchasing process.

There wasn't any payment failure or unexpected behavior when purchasing products within my available credit.

At this point, I was initially confused because I couldn't identify anything suspicious.

## 3. Changing My Perspective

One important thing I realized during this lab was that I needed to look at the application differently.

A normal user simply follows the workflow provided by the application.

They select a product, add it to the cart, and complete the purchase.

However, while testing for business logic vulnerabilities, I shouldn't restrict myself to the intended workflow.

I started thinking about other possibilities:

- What happens if I modify the submitted parameters?
- Does the application validate the values independently?
- Can I change the product price?
- Does the server actually enforce the purchasing rules?

This change in perspective helped me identify something interesting.

## 4. Identifying the Client-Controlled Price Parameter

While examining the purchasing workflow, I noticed that the product price was included in the HTTP request.

I used Burp Suite to intercept the request generated when adding the jacket to the cart.

The request was sent to:

```
POST /cart HTTP/2
```

The relevant request body contained:

```
productId=1&redir=PRODUCT&quantity=1&price=133700
```

The interesting parameter was:

```
price=133700
```

This indicated that the product price was being submitted by the client.

I realized that if the application trusted this value instead of independently validating the actual product price on the server, there might be an opportunity to manipulate the purchasing process.

## 5. Exploitation: Manipulating the Product Price

After identifying the price parameter, I sent the request to Burp Suite Repeater.

I then modified the submitted price.

**Original request:**

```
productId=1&redir=PRODUCT&quantity=1&price=133700
```

**Modified request:**

```
productId=1&redir=PRODUCT&quantity=1&price=13
```

I reduced the price from `133700` to `13`.

I forwarded the modified request to the application and continued with the purchasing workflow.

What I discovered was that the application accepted the modified price.

This was the actual weakness I was looking for.

## 6. What Finally Worked

After forwarding the modified request, I continued with the checkout process.

The application accepted the purchase, even though the original product price was significantly higher.

The final order confirmation displayed:

- **Product:** Lightweight "l33t" Leather Jacket
- **Displayed product price:** $1337.00
- **Order total:** $0.26
- **Remaining store credit:** $75.60
- **Order status:** Your order is on its way!

The application also displayed:

> Congratulations, you solved the lab!

## 7. What I Understood

### Excessive Trust in Client-Side Controls

The main vulnerability was that the application trusted a price value supplied by the client.

The browser is controlled by the user, meaning any value transmitted through an HTTP request can potentially be modified.

Even if the frontend doesn't provide an option to edit the price, an attacker can intercept the request and modify it using Burp Suite.

### Why the Vulnerability Exists

The application should independently determine the actual product price on the server.

However, in this lab, the server accepted the price submitted through the request.

The attack worked because the application failed to enforce the original product price during purchase processing.

### My Main Observation

I initially thought there might be a vulnerability somewhere in the normal purchasing workflow.

However, the important discovery was that the vulnerability wasn't necessarily visible through normal application usage.

I had to experiment with the application's behavior and test possibilities outside its intended workflow.

That was what eventually exposed the business logic flaw.

## 8. Important Lessons

1. **Don't restrict testing to the intended workflow.** Explore how the application behaves when unexpected inputs are provided.
2. **Inspect HTTP requests carefully.** Important business decisions may depend on parameters submitted by the client.
3. **Never trust client-controlled values.** Prices, quantities, discounts and account balances should not be trusted simply because they originate from the application's frontend.
4. **Use Burp Suite Repeater.** It allows me to modify individual parameters and observe how the application responds.
5. **Understand the business rules.** Sometimes the vulnerability isn't in a traditional technical component but in how the application implements its business logic.

## 9. My Key Takeaway

The biggest lesson from this lab was about changing my perspective while testing applications.

A normal user follows the workflow designed by the developer.

As a security tester, I need to understand that workflow and then investigate what happens when I move outside its intended boundaries.

In this lab, changing a single client-controlled parameter exposed a significant weakness in the purchasing process.

**The application trusted the client to determine the product price, when that decision should have been enforced entirely on the server.**

---

### Related Topics

- Business Logic Vulnerabilities
- Client-Side Controls
- Burp Suite
- HTTP Request Manipulation
- Parameter Tampering
- Server-Side Validation

#PortSwigger #BusinessLogicVulnerabilities #WebSecurity #BurpSuite #ParameterTampering
