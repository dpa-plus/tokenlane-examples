# Tokenlane workflows for n8n

Download a workflow JSON and use **Import from file** in n8n. Tested on n8n 3.5.8 with synthetic inputs. Both examples run manually, stop on errors and leave final decisions to a reviewer.

## Setup

Create a key in your [Tokenlane business workspace](https://tokenlane.de/). Restrict it to the models and budget needed for this workflow. In n8n, create a Header Auth credential with the name `Authorization` and value `Bearer YOUR_KEY`. Select the credential in both HTTP Request nodes. Do not paste secrets into the workflow. Execute the sample before replacing any input.

### [Invoice extraction](invoice.json)

Read a synthetic PDF with Tokenlane OCR, check the page text and extract an invoice ID, currency and numeric total. Expect `INV-2026-147`, `EUR`, `147.50` and `needs_review: true`. A blank page or incomplete fields stops the workflow. This is a review queue, not payment authorization. Check the original document. Use a PDF data URL from a trusted source in the `pdf` field. The OCR service sees the document and the chat model receives its text.

### [Support triage](redact.json)

Use a message expected to contain contact information. The detector receives the original message. The next node checks for placeholders and remaining email or phone patterns before sending the masked text to a chat model. Expect `queue: access` and `needs_review: true`. No matches, missing data or an unexpected queue stop processing. Detection can miss personal data. Review your retention settings and downstream integrations.

## Operating notes

Choose model IDs in **Sample input**. Both API steps can incur costs. For a 401 check that the credential contains the Bearer prefix. For a routing error check the model, workspace permissions and provider rules. Disable execution storage and inspect your instance's logging before using customer data. A manual run can still expose inputs in the editor.

These workflows use built-in nodes so they need no community package. The HTTP steps expose the OCR model, entity categories and response format directly. For reusable credentials, binary uploads and a native chat model, see [Tokenlane for n8n](https://github.com/dpa-plus/n8n-nodes-tokenlane).
