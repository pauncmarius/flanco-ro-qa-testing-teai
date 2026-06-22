# flanco-ro-qa-testing-teai

## TEAI Project – Testing the Flanco.ro Web Application

This repository contains the documentation and materials produced for the TEAI project on testing the **Flanco.ro** web application, an e-commerce platform for selling electronics, home appliances, IT&C products, gaming gear, automotive accessories, and home & garden items.

The project focuses on analyzing the application from the perspective of software specifications, functional and non-functional requirements, and on defining a software test plan for the platform's main flows.

---

## Author

- **Paun Marius**
- Project: **SIA-Echipa-24-FLANCO**
- Application analyzed: **Flanco.ro**
- Course: **TEAI**

---

## Project Objective

The purpose of the project is to verify the Flanco.ro application's compliance with the defined requirements and to identify issues that may affect correct functioning, security, performance, or user experience.

Testing focuses on validating the application's main flows, such as:

- creating and authenticating a customer account;
- browsing the product catalog;
- viewing product details;
- adding products to the cart;
- reserving products in-store;
- choosing delivery and payment methods;
- accessing support, returns, warranty, and service pages;
- form validation;
- verifying secure access to the "My Account" area.

---

## Functionalities Analyzed

The Flanco.ro application was analyzed based on the following main modules:

### 1. Customer Account Management

- customer account creation;
- account login;
- password recovery;
- access to the "My Account" section;
- newsletter subscription.

### 2. Catalog Management and Product Exploration

- browsing categories and subcategories;
- product viewing;
- displaying prices, discounts, and ratings;
- browsing the digital catalog;
- checking product availability.

### 3. Cart, Reservation, and Payment Management

- adding products to the cart;
- viewing the shopping cart;
- online reservation and in-store pickup;
- selecting county, city, and store;
- choosing a payment method.

### 4. Delivery, Returns, Warranty, and After-Sales

- home delivery;
- locker delivery;
- extended returns;
- extended warranty;
- service and after-sales support.

### 5. Information, Assistance, and Commercial Services

- contact page;
- FAQ section;
- terms and conditions;
- payment information;
- financing campaigns;
- newsletter.

---

## Types of Testing Included

The project covers the following types of testing:

- interface testing;
- positive testing;
- negative testing;
- boundary value testing;
- security testing;
- main flow testing;
- business requirement testing;
- White Box testing;
- cross-browser testing;
- stress testing;
- documentation testing;
- commercial document quality testing.

---

## White Box Component

For White Box testing, a Python simulation of a shopping cart module was implemented.

Simulated functionalities include:

- adding products to the cart;
- VAT calculation;
- calculating the grand total;
- partial or full removal of products;
- applying a voucher;
- calculating shipping cost;
- verifying authentication before completing the order;
- choosing the delivery and payment method.

---

## Testing Environment

Testing is carried out in the following environment:

- Operating system: Windows 10 / Windows 11;
- Browsers: Google Chrome, Mozilla Firefox, Microsoft Edge, Safari;
- Tools: DevTools, Python, Visual Studio Code, Playwright/TestCafe, JMeter, Word/Excel;
- Application under test: https://www.flanco.ro/

---

## Non-Functional Requirements Tracked

The project includes requirements regarding:

- application performance;
- personal data security;
- use of HTTPS connections;
- compatibility with modern browsers;
- portability across desktop and mobile;
- application maintenance;
- data integrity and validation.

---

## Expected Results

This project aims to achieve:

- validation of the application's main flows;
- identification of functional and non-functional defects;
- verification of correct access based on user role;
- verification of data security and validation;
- documentation of tests and results;
- traceability between requirements and test cases.

---

## Notes

Testing is performed on the publicly visible functionalities of the Flanco.ro application.

The following are NOT tested:

- the application's actual internal infrastructure;
- Flanco.ro's official source code;
- internal administration functions;
- real transactions or payments;
- real external integrations with banking or delivery services.

---

## Project Status

Project carried out for academic purposes for the **TEAI** course.
