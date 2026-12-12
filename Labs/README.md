# Business Logic Vulnerabilities – Web Security Academy

![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=flat-square)
![Topic](https://img.shields.io/badge/Topic-Business%20Logic%20Vulnerabilities-red?style=flat-square)
![Labs](https://img.shields.io/badge/Labs-01-blue?style=flat-square)

## Overview

This directory contains my hands-on exploration of **Business Logic Vulnerabilities** through PortSwigger Web Security Academy labs.

Business Logic Vulnerabilities occur when an application's business rules, workflows, or processes are implemented incorrectly, allowing attackers to manipulate application behavior in unintended ways.

Unlike traditional technical vulnerabilities, these flaws often arise from incorrect assumptions about how users interact with an application's functionality.

Through practical labs, I explore how these vulnerabilities can be identified, exploited, and prevented.

## Learning Objectives

- Understand how business logic vulnerabilities occur.
- Identify weaknesses in application workflows and business rules.
- Analyze HTTP requests and responses using Burp Suite.
- Manipulate application parameters to bypass business restrictions.
- Understand the security impact of improper server-side validation.
- Learn secure implementation practices and mitigation techniques.

## Lab Progress

| # | Lab | Difficulty | Status |
|---|---|---|---|
| 01 | [Excessive trust in client-side controls](Lab%20-%2001/README.md) | Apprentice | ![Solved](https://img.shields.io/badge/Solved-brightgreen?style=flat-square) |

## Repository Structure

```text
Lab/
│
├── Lab - 01/
│   ├── README.md
│   └── screenshots/
│       ├── 01-lab-solved.png
│       ├── 02-cart-price-parameter.png
│       └── 03-manipulated-price.png
│
└── README.md
```

## Tools & Technologies

- **Burp Suite:** Intercepting, inspecting, and modifying HTTP requests.
- **Browser Developer Tools:** Analyzing client-side application behavior.
- **PortSwigger Web Security Academy:** Hands-on vulnerability labs.

## Key Takeaway

Business logic vulnerabilities demonstrate that an application can be technically functional while still being fundamentally insecure.

Understanding how an application is supposed to behave is just as important as understanding how its underlying technology works.

The objective is not just to find vulnerabilities, but to understand the logic behind them, demonstrate their impact, and identify effective mitigations.

---

**Platform:** [PortSwigger Web Security Academy](https://portswigger.net/web-security)

**Focus:** Business Logic Vulnerabilities | Practical Exploitation | Security Research
