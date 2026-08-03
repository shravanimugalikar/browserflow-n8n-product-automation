# Browserflow Integration (No-Code Browser Automation)

A complete no-code browser automation workflow built using **Browserflow**, **n8n**, **Google Sheets**, **Slack**, and **Cloudflare Tunnel**. This project demonstrates how to automate browser interactions, extract structured web data, and integrate it into an event-driven automation workflow.

---

## Project Overview

This project demonstrates an end-to-end browser automation pipeline using Browserflow and n8n.

The original implementation guide referenced a supplier invoice portal that is not publicly accessible. To provide a fully reproducible implementation, the workflow has been adapted using **SauceDemo**, a public web application designed for automation testing, while preserving the same browser automation concepts.

The automation performs the following tasks:

- Automatically logs into SauceDemo
- Waits for the inventory page to load
- Loops through all available products
- Extracts product names and prices
- Sends extracted data to n8n via HTTP Webhook
- Stores product data in Google Sheets
- Sends Slack notifications after successful processing

---

## Architecture

```text
                   +----------------------+
                   |      Browserflow     |
                   |----------------------|
                   | • Visit SauceDemo    |
                   | • Login              |
                   | • Wait for Page      |
                   | • Loop Products      |
                   | • Extract Data       |
                   +----------+-----------+
                              |
                              | HTTP POST
                              |
                              ▼
                 +----------------------------+
                 |    Cloudflare Tunnel       |
                 +-------------+--------------+
                               |
                               ▼
                    +-----------------------+
                    |         n8n           |
                    |-----------------------|
                    | Browserflow Webhook   |
                    | Format Product Data   |
                    | Google Sheets         |
                    | Slack Notification    |
                    +------+----------------+
                           |
             +-------------+-------------+
             |                           |
             ▼                           ▼
   +-------------------+        +------------------+
   |   Google Sheets   |        |      Slack       |
   | Product Database  |        | Notification     |
   +-------------------+        +------------------+
```


---

## Technologies Used

- Browserflow
- n8n
- SauceDemo
- Google Sheets
- Slack
- Cloudflare Tunnel
- HTTP Webhooks

---

## Workflow Features

### Browserflow

- Login Automation
- Wait Actions
- Loop Elements
- Extract Text
- HTTP Request
- Variable Handling

### n8n

- Webhook Trigger
- Edit Fields
- Google Sheets
- Slack Notification

---

## Browserflow Workflow

The Browserflow automation performs the following sequence:

1. Visit SauceDemo
2. Enter username
3. Enter password
4. Login
5. Wait for inventory page
6. Loop through every product
7. Extract product name
8. Extract product price
9. Send data to n8n via HTTP Request

---

## n8n Workflow

```text
Browserflow Product Webhook
             │
             ▼
     Format Product Data
             │
             ▼
Store Products in Google Sheets
             │
             ▼
   Send Slack Notification
```

### Workflow Description

| Node | Purpose |
|------|---------|
| **Browserflow Product Webhook** | Receives product data sent from Browserflow |
| **Format Product Data** | Organizes incoming product name and price |
| **Store Products in Google Sheets** | Appends each product as a new row |
| **Send Slack Notification** | Sends a confirmation message after successful processing |


---

## Google Sheets Output

Each product processed by Browserflow is appended as a new row.

| Product Name | Product Price |
|--------------|---------------|
| Sauce Labs Backpack | $29.99 |
| Sauce Labs Bike Light | $9.99 |
| Sauce Labs Bolt T-Shirt | $15.99 |
| Sauce Labs Fleece Jacket | $49.99 |
| Sauce Labs Onesie | $7.99 |
| Test.allTheThings() T-Shirt (Red) | $15.99 |

---

## How It Works

1. Browserflow launches SauceDemo.
2. Login credentials are entered automatically.
3. Browserflow waits for the inventory page.
4. Every product card is processed using Loop Elements.
5. Product name and price are extracted.
6. Browserflow sends each product to an n8n webhook.
7. n8n formats the incoming data.
8. Google Sheets stores each product.
9. Slack confirms successful processing.

---

## Learning Outcomes

This project demonstrates:

- No-code browser automation
- Browser interaction automation
- DOM element selection
- Data extraction using loops
- HTTP API integration
- Webhook communication
- Workflow orchestration with n8n
- Google Sheets integration
- Slack notifications
- Cloudflare Tunnel configuration

---
## Author

Shravani Mugalikar

