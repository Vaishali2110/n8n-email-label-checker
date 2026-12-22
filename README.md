# Email Label Checker in n8n

An n8n workflow that checks if a support email has the right label. An LLM (Groq) classifies each email **without seeing the given label**. If its answer is different, the email is flagged for human review.

## Problem

Support emails are labeled by people, and some labels are wrong. Checking them by hand is slow. This workflow checks each email as soon as it arrives.

## How it works

```
Webhook -> Edit Fields -> Basic LLM Chain (Groq) -> If -> Data Table -> Respond to Webhook
                                   |
                              error branch -> Data Table (status = error)
```

1. **Webhook (POST)** receives `email_text` and `given_label`.
2. **Edit Fields** keeps only the two fields we need.
3. **Basic LLM Chain** uses Groq (`openai/gpt-oss-20b`, default temperature) to pick one class. The model does **not** see `given_label`, so it cannot copy it.
4. **If** compares the model's class with the given label (after trim and lowercase).
   - Different -> `needs_review`
   - Same -> `ok`
5. **Data Table** saves the email, given label, predicted label and status.
6. **Respond to Webhook** sends the saved row back to the caller.
7. **Error handling:** Retry On Fail is on. If the model still fails, the email is saved with `status = error`, so no email is lost.

## Classes

| Class | Meaning |
|---|---|
| billing | charges, invoices, payment problems |
| delivery | shipping, tracking, parcel issues |
| refund | asking for money back or returns |
| technical | app, website, login, bugs |
| other | general questions that fit none above |

## Test and results

I sent 30 labeled emails from a CSV to the production webhook URL with a small Python loop (1 second wait between requests).

- 30 emails processed, 20 `ok`, 10 `needs_review`
- The CSV has 9 truly wrong labels (my own ground truth). All 9 were flagged.
- 1 false alarm: "How do I change my profile photo" (given `other`, model said `technical`).
- On this set: precision 9/10, recall 9/9.

## Limits

- Only 30 emails, so these numbers are a small test, not proof.
- Temperature is the default, so results can change a little between runs.
- Some emails can fit two classes (for example, billing and refund), so ground truth is not always clear.
- The webhook has no authentication. This is fine for a demo with fake data, but not for real use.

## What I learned

- n8n basics: trigger, node, workflow, credentials, webhook (test URL vs production URL)
- Passing data between nodes with expressions, for example `{{ $json.body.email_text }}`
- Routing with an If node, saving results in a Data Table, and sending an API response
- Retry and error branches for reliability
- Hiding the given label from the model reduces bias
- Hidden spaces and tabs in values can break filters

## Files

- `workflow.json` - the exported n8n workflow (no API keys inside)
- `screenshots/` - canvas, data table and test output
