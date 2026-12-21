# AI-Powered Delivery Exception & Recovery System

An n8n automation that detects delayed deliveries, uses Google Gemini to recommend a recovery plan, logs the exception to Google Sheets, and automatically emails the customer.

## Business Problem

When a delivery is delayed, support teams handle it manually: reading the case, deciding on compensation, logging it, and writing an apology. This is slow and inconsistent. This workflow automates the whole process in seconds.

## Workflow

![Workflow canvas](workflow-screenshot.png)

| Step | Node | Purpose |
|------|------|---------|
| 1 | Webhook | Receives delivery data |
| 2 | IF | Checks if the delivery is delayed |
| 3 | Edit Fields | Cleans and prepares the data |
| 4 | AI Agent (Gemini) | Rates severity, recommends action and compensation, drafts customer message |
| 5 | Google Sheets | Logs the exception details |
| 6 | Gmail | Notifies the customer |

## Tech Stack

n8n, Google Gemini, Google Sheets, Gmail, Postman

## Sample Input

```json
{
  "delivery_id": "DEL1011",
  "customer_name": "Test User",
  "email": "customer@example.com",
  "delivery_delay_hours": 5,
  "delivery_status": "delayed"
}
```

## Sample AI Output

```
Severity: High
Recommended Action: Expedite the delivery via priority shipping
Compensation: Free delivery and a 20% discount
Customer Message: Dear Test User, we sincerely apologize for the delay...
```

![Google Sheet output](sheet-output.png)

## How to Run It

1. In n8n, open a new workflow, click **⋯ → Import JSON**, and choose `delivery-exception-workflow.json`.
2. Add your own credentials:
   - **Google Gemini:** free API key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
   - **Google Sheets** and **Gmail:** sign in with Google
3. Create a Google Sheet with these headers in row 1:
   `delivery_id`, `customer_name`, `email`, `delay_hours`, `recovery_status`, `ai_output`
4. In the Google Sheets node, select your sheet.
5. In the Gmail node, check the recipient is mapped to the `email` field.
6. Click **Execute workflow** in n8n.
7. Send the sample input to the Webhook **test URL** using Postman or curl:

```bash
curl -X POST "YOUR_WEBHOOK_TEST_URL" \
  -H "Content-Type: application/json" \
  -d '{"delivery_id":"DEL1011","customer_name":"Test User","email":"your@email.com","delivery_delay_hours":5,"delivery_status":"delayed"}'
```

> To receive the test email, put your own address in the `email`
> field of the JSON you send to the webhook. No changes are needed
> inside n8n.

## Expected Result

- All nodes turn green in n8n
- A new row appears in your Google Sheet
- The customer receives an email with the recovery message

## Future Improvements

- Handle the on-time (false) branch
- Send only the customer message in the email
- Add severity-based routing (e.g. alert a manager for High severity)
- Connect to a real delivery system API

## Author

customer
