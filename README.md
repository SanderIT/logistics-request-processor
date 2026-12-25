# Logistics Request Processor

An n8n automation that reads PDF transport requests with AI, checks them with fixed rules and asks the customer for missing data.

![Workflow diagram](workflow-diagram.png)

## The problem

Dispatchers at transport companies receive orders as PDF files. They open each file, copy the route, cargo, weight and dates into a spreadsheet, and look for mistakes by eye: a missing weight, an unloading date before the loading date, the same order sent twice. When something is missing, they e-mail the customer and later type the answer in by hand.

This project does the routine part and leaves the unclear cases to a person.

## How it works

**Workflow 1, `01_intake`**

1. The dispatcher uploads a PDF through a form.
2. Gemini extracts the origin, destination, cargo, weight, dates and customer e-mail.
3. JavaScript checks the data and sets a status.
4. The request is saved in Google Sheets together with the reason for its status.
5. If data is missing, a Gmail draft with a request number is prepared. The dispatcher reads it, sends it and sets the status to `waiting_client`.

**Workflow 2, `02_reply`**

1. Gmail is checked every minute for replies with a request number in the subject.
2. The quoted text is removed and Gemini reads only the customer's answer.
3. Empty fields are filled in. If the customer gives a different weight or date than the one already saved, the request goes to `review`.
4. The same checks run again and the row in Google Sheets is updated.

## What is checked

| Check | Result |
|---|---|
| Origin, destination, cargo, weight or loading date is missing | `needs_info`, an e-mail draft is prepared |
| Customer e-mail is missing | `review` |
| Weight is zero, negative or above 24,000 kg | `review` |
| Unloading date is before the loading date | `review` |
| Same customer, route and loading date as an earlier request | `review`, possible duplicate |
| AI answer is not valid JSON | `review` |
| Everything is fine | `ready` |

If a request has several problems, `review` wins over `needs_info`.

## Why the checks are in code

AI is good at reading documents with different layouts, but it can give different answers to the same question. The rules must give the same result every time, so AI only extracts the data and code makes the decision.

## Test results

All six test requests got the expected status. The data in them is fictional.

| File | What it tests | Status |
|---|---|---|
| `01_complete.pdf` | All data is present | `ready` |
| `02_missing_fields.pdf` | No weight and no loading date | `needs_info` |
| `03_contradictions.pdf` | 80,000 kg, unloading before loading | `review` |
| `04_no_email.pdf` | No customer e-mail | `review` |
| `05_duplicate.pdf` | Same order as 01, written in capitals | `review` |
| `06_free_text.pdf` | Plain text, two e-mails, weight in tonnes | `ready` |

The reply was also tested end to end: after the customer's e-mail, request 02 changed to `ready` without a manual run.

## Setup

1. Import `01_intake.json` and `02_reply.json` into n8n.
2. In Google Sheets, create a sheet with a tab named `paper1` and these columns in the first row: `document_id`, `status`, `created_at`, `request_id`, `origin`, `destination`, `cargo`, `weight_kg`, `load_date`, `unload_date`, `customer_email`, `issues`.
3. Connect your own Google Sheets and Gmail accounts in the nodes that use them.
4. In `HTTP Request` and `Extract_Reply`, create a Header Auth credential: name `x-goog-api-key`, value is your Gemini API key.
5. Replace `YOUR_SHEET_ID` in every Google Sheets node with the ID of your sheet.
6. In `Create a draft1`, replace `you@example.com` with the address that should receive the e-mail.
7. Publish both workflows.

## Limitations

This is a portfolio demo, not a production system.

- The sender of a reply is not compared with the customer e-mail in the request.
- There is no alert when a workflow fails.
- The dispatcher sets `waiting_client` by hand after sending the e-mail.
- In the demo, drafts go to a test address instead of the customer.
- The 24,000 kg limit is an assumption and should be set by the company.

## Tools

n8n (self-hosted in Docker), Gemini API, Gmail, Google Sheets, JavaScript.

I built and tested the workflows myself. The JavaScript code was written with the help of AI.
