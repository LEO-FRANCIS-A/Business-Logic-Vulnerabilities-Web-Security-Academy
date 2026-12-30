# Lab 07: Insufficient workflow validation

> [!NOTE]
> **Lab Status**
>
> - **Platform:** PortSwigger Web Security Academy
> - **Topic:** Business Logic Vulnerabilities
> - **Difficulty:** Practitioner
> - **Status:** Solved
> - **Tools:** Burp Suite, Burp Repeater

## 1. What I Was Trying to Achieve

The objective of this lab was to purchase the **Lightweight l33t leather jacket**, which cost $1,337.

The lab provided the following credentials:

```text
Username: wiener
Password: peter
```

However, the application initially provided only $100 in store credit.

```text
Available Store Credit: $100
Target Product Price: $1,337
```

Since my available credit was insufficient to purchase the target product, I needed to investigate the application's purchasing workflow and identify whether there was any business logic weakness.

## 2. Initial Investigation

I initially logged in using the credentials provided by the lab.

Before attempting anything unusual, I wanted to understand how the normal purchasing process worked.

My first approach was to purchase a cheaper product costing less than $100.

While performing this normal transaction, I monitored the HTTP traffic using Burp Suite.

This helped me understand how the application handled the different stages of a purchase.

Instead of immediately trying to manipulate the product price, I wanted to understand the complete business workflow first.

## 3. Mapping the Normal Purchasing Workflow

While monitoring the requests in Burp Suite, I identified four important endpoints involved in the purchasing process.

The endpoints were:

| Step | HTTP Method | Endpoint | Purpose |
|---|---|---|---|
| 1 | POST | `/cart` | Add a product to the shopping cart |
| 2 | GET | `/cart` | Retrieve the shopping cart |
| 3 | POST | `/cart/checkout` | Initiate the checkout process |
| 4 | GET | `/cart/order-confirmation` | Access the order-confirmation page |

### Step 1: Adding a Product to the Cart

When I added a product through the application interface, I observed a POST request to the `/cart` endpoint.

![Adding product to cart](screenshots/post_cart.png)

This request was responsible for adding the selected product to my shopping cart.

### Step 2: Viewing the Shopping Cart

After adding the product, the application generated a GET request to the `/cart` endpoint.

![Viewing shopping cart](screenshots/get_cart.png)

This allowed me to retrieve the current cart contents and inspect the selected product.

### Step 3: Checkout

The next important endpoint was:

```http
POST /cart/checkout HTTP/2
```

![Checkout request](screenshots/checkout.png)

This endpoint was responsible for the checkout stage of the purchasing workflow.

During the normal purchasing process, the application expected me to proceed through this stage before reaching order confirmation.

### Step 4: Order Confirmation

Finally, I identified the order-confirmation endpoint:

```http
GET /cart/order-confirmation?order-confirmed=true HTTP/2
```

This was the endpoint that eventually caught my attention.

After identifying all four requests, I had a better understanding of how the application handled a purchase from beginning to end.

## 4. Identifying the Workflow Weakness

After mapping the complete workflow, I started thinking about how independently each endpoint validated the purchasing process.

The application expected users to follow this sequence:

```text
Add Product to Cart
        |
        v
View Shopping Cart
        |
        v
Checkout
        |
        v
Order Confirmation
```

However, I wanted to investigate whether the application actually verified the previous stage before allowing the next stage.

My main question was:

**What happens if I skip the checkout process and directly access the order-confirmation endpoint?**

I suspected that the application might not independently validate whether the checkout operation had actually been completed.

This became my main testing approach.

## 5. Exploiting the Vulnerability

After understanding the workflow, I added the target product, the Lightweight l33t leather jacket, to my shopping cart.

The product cost $1,337, while my available store credit was only $100.

Therefore, I knew that proceeding through the normal checkout process would not allow me to purchase the product.

Instead of following the normal workflow, I decided to interact directly with the order-confirmation endpoint using Burp Suite Repeater.

My approach was to skip the checkout stage entirely.

I sent a direct request to:

```http
GET /cart/order-confirmation?order-confirmed=true HTTP/2
```

The important parameter was:

```text
order-confirmed=true
```

Rather than submitting the checkout request, I directly requested the order-confirmation URL.

![Direct order confirmation request](screenshots/order_confirmation.png)

Interestingly, the server accepted my request.

This was the important observation.

The application did not adequately verify whether I had completed the previous checkout stage before processing the order-confirmation request.

In other words, I was able to access a later stage of the purchasing workflow without following the intended sequence.

The application was not properly validating the business state before allowing the operation.

## 6. Understanding What Actually Happened

The main weakness was that the application treated the order-confirmation request as if the preceding purchasing workflow had already been completed.

However, simply accessing an order-confirmation endpoint should not be sufficient to establish that a legitimate purchase has taken place.

The server should independently verify:

- Whether the product was added to the cart.
- Whether the checkout process was completed.
- Whether the required payment conditions were satisfied.
- Whether a valid order existed.
- Whether the transaction was eligible for confirmation.

Instead, the application accepted the direct request without adequately validating the previous workflow state.

This allowed me to bypass the intended purchasing sequence.

### Normal Workflow vs. My Approach

**Expected workflow:**

```text
Add Product to Cart
        |
        v
View Shopping Cart
        |
        v
Checkout
        |
        v
Validate Purchase
        |
        v
Order Confirmation
```

**My approach:**

```text
Add Product to Cart
        |
        v
View Shopping Cart
        |
        v
Identify Checkout Endpoint
        |
        v
Skip Checkout
        |
        v
Directly Access Order Confirmation
        |
        v
Server Accepts Unexpected Request
        |
        v
Lab Solved
```

## 7. Lab Completion

After sending the direct order-confirmation request, the application displayed the successful lab completion message.

![Lab successfully completed](screenshots/lab_solved.png)

**Lab Status: Solved.**

## 8. My Observations and Root Cause Analysis

One thing I found interesting in this lab was how the application handled different stages of the purchasing process.

Initially, I thought the main challenge would involve manipulating the product price or finding a way to increase my store credit.

But after inspecting the HTTP traffic, I realized that the application had a bigger problem.

The application was not properly maintaining and validating the state of the purchasing workflow.

It assumed that users would always complete the checkout process before requesting order confirmation.

However, from my testing, I found that I could directly access the final endpoint without completing the expected previous stage.

The root cause was insufficient server-side workflow validation.

The application should have maintained a server-controlled transaction state and verified that all required conditions were satisfied before confirming an order.

Instead, it trusted the incoming request without adequately checking the previous workflow state.

## 9. Security Impact

In a real-world application, insufficient workflow validation could lead to:

- **Payment Bypass:** Attackers may reach later purchasing stages without completing the required payment process.
- **Unauthorized Transactions:** Applications may process transactions without satisfying the required business conditions.
- **Financial Loss:** Products or services could potentially be delivered without valid payment authorization.
- **Business Logic Manipulation:** Attackers may exploit unexpected sequences of application operations.
- **Transaction Integrity Issues:** The application may process orders in invalid or unexpected states.

The actual impact depends on how the application implements its transaction and payment mechanisms.

## 10. Mitigation

To prevent this type of vulnerability:

1. **Validate Workflow State on the Server:** Every sensitive operation must verify that the required previous stages have been completed.
2. **Do Not Trust Client-Controlled Parameters:** Parameters such as `order-confirmed=true` should never independently establish that a purchase is valid.
3. **Validate Payment Status:** Before confirming an order, verify the payment status through trusted server-side transaction records.
4. **Enforce Valid State Transitions:** Orders should move through legitimate states, such as pending, paid, and confirmed.
5. **Protect Against Request Replay:** Prevent previously observed requests from being reused to perform unintended transactions.
6. **Maintain Transaction Integrity:** Associate checkout and confirmation operations with a server-controlled transaction or order identifier.

## 11. My Key Learnings

This lab taught me the importance of understanding the complete workflow of an application before testing its business logic.

Initially, I focused on understanding the normal purchasing process.

By monitoring the HTTP traffic, I identified four endpoints and understood how the application handled each stage.

The interesting part was that I didn't need to manipulate the product price or find a way to increase my store credit.

I simply questioned whether the application actually validated the previous workflow state.

That question led me to skip the checkout stage and directly access the order-confirmation endpoint.

A few important things I learned:

- Understanding the normal application workflow is an important part of business logic testing.
- Applications should not assume that users will follow the intended sequence of operations.
- Every endpoint must independently validate the required business conditions.
- Directly accessing later-stage endpoints can expose workflow validation weaknesses.
- Burp Suite Repeater is useful for testing endpoints independently and sending requests in unexpected sequences.
- Client-controlled parameters should not be treated as proof of completed business operations.
- A successful HTTP response does not necessarily mean that the underlying business operation was performed correctly.

### Final Takeaway

**An application should validate what has actually happened, not simply assume that the user has completed the previous steps.**

My biggest learning from this lab was the importance of testing application workflows as a sequence of independent HTTP requests.

As a penetration tester, I should first understand the intended workflow and then challenge its assumptions by skipping steps, replaying requests, and accessing endpoints directly.

Sometimes, the vulnerability is not in an individual endpoint but in how multiple endpoints interact with each other.

---

## Related Topics

- Business Logic Vulnerabilities
- Insufficient Workflow Validation
- State Machine Testing
- HTTP Request Manipulation
- Burp Suite
- Burp Repeater
- Payment Logic Flaws
- Transaction Integrity

#PortSwigger #BusinessLogicVulnerabilities #WorkflowValidation #BurpSuite #WebSecurity
