# AI Customer Support Agent

An AI-powered customer support workflow built using **n8n, Google Gemini, Supabase, Google Sheets, and Gmail**. It answers FAQ questions, retrieves customer orders, and handles cases requiring human intervention.

## 1. Features

- **FAQ Support (RAG):** Retrieves company information from Supabase.
- **Order Lookup:** Retrieves order details from Google Sheets using the order ID and customer email.
- **Conversation Memory:** Maintains context using session-based memory.
- **Human Handoff:** Handles unanswered questions and cancellation requests requiring approval.
- **Cancellation Approval:** Updates the order status only after human approval.

## 2. Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | LLM and embeddings |
| Supabase | FAQ vector database |
| Google Sheets | Order storage |
| Gmail | Human handoff and approval |

## 3. Prerequisites

- Active n8n instance.
- Google Gemini API key.
- Supabase project.
- Google account with Sheets and Gmail access.
- Company FAQ document.
- Orders spreadsheet.

## 4. Setup Instructions

### Step 1: Import Workflow

1. Open n8n and create a workflow.
2. Select **Import from File** or **Import from Clipboard**.
3. Import `workflow.json` and save.

### Step 2: Configure Gemini

1. Generate an API key through [Google AI Studio](https://aistudio.google.com/).
2. Configure the credentials in the Google Gemini Chat Model and Embeddings nodes.
3. Verify that the selected models are supported by your account.

### Step 3: Configure Supabase

1. Create a project at [Supabase](https://supabase.com/).
2. Obtain your project URL and API key.
3. Create a vector table named `documents`.
4. Ensure its vector dimensions match the selected embedding model.
5. Configure both Supabase Vector Store nodes using the same credentials and table.

The workflow uses:
- **Insert mode** for FAQ document ingestion.
- **Retrieve-as-tool mode** for FAQ searches.

### Step 4: Upload the FAQ Document

Prepare a document containing company information, products, shipping, returns, and other relevant policies.

1. Open the document ingestion webhook.
2. Activate or test the webhook.
3. Send a POST request containing the FAQ file as binary data.
4. Ensure the binary property matches the Default Data Loader configuration.

The workflow generates embeddings and stores them in Supabase.

### Step 5: Configure Google Sheets

Prepare a spreadsheet with these columns:

`order_id`, `customer_name`, `customer_email`, `order_date`, `items`, `total_jod`, `status`, `carrier`, `tracking_number`, `estimated_delivery`, `delivered_date`, `city`, `notes`.

1. Connect your Google account to the `order lookup` node.
2. Select your spreadsheet and worksheet.
3. Configure the `Update row in sheet` node with the same spreadsheet.
4. Ensure records are matched using `order_id`.

### Step 6: Configure Gmail

Configure the two Gmail nodes:

- **Support Handoff:** Connect Gmail and replace the recipient with the support team's email.
- **Cancellation Approval:** Connect Gmail, set the approval recipient, and verify that the approval response is connected to the `Approved?` condition.

Both nodes have a five-minute waiting limit in the provided configuration.

### Step 7: Configure the Chat Webhook

1. Open `Webhook1` and copy its production URL.
2. Configure your chatbot or frontend to send POST requests to it.

Example request:

```json
{
  "chatInput": "Where is my order?",
  "sessionId": "customer-session-001"
}
```

The response is returned as JSON:

```json
{
  "output": "Your order information..."
}
```

Use the same `sessionId` to maintain conversation memory.

## 5. Workflow Execution

1. **Customer Input:** Receives a message through the webhook.
2. **AI Processing:** Gemini determines the required information source.
3. **Information Retrieval:** Uses Supabase for FAQ questions and Google Sheets for order inquiries.
4. **Response Processing:** Extracts order and handoff information.
5. **Conditional Routing:** Returns normal answers directly, forwards unanswered questions to human support, or requests cancellation approval.
6. **Final Response:** Returns the result through the webhook.

## 6. Testing

| Scenario | Expected Behavior |
|---|---|
| FAQ question | Retrieves an answer from the knowledge base. |
| Order inquiry | Retrieves matching order information. |
| Missing order details | Requests the required information. |
| Unanswered question | Triggers human handoff. |
| Cancellation request | Requests human approval. |
| Approved cancellation | Updates the order status to `Cancelled`. |
| Declined cancellation | Informs the customer that the request was declined. |

## 7. Configuration Notes

- Replace imported credentials with your own.
- Update Gmail recipient addresses and Google Sheets references.
- Match Supabase vector dimensions to the embedding model.
- The chat webhook requires `chatInput` and `sessionId`.
- The document ingestion webhook is separate from the chat webhook.
- Cancellation updates require human approval.

## 8. Troubleshooting

| Issue | Possible Solution |
|---|---|
| Gemini API errors | Check API key, model availability, and quota. |
| Supabase dimension mismatch | Verify embedding dimensions. |
| FAQ retrieval fails | Check document upload and indexing. |
| Google Sheets errors | Verify credentials, access, and column names. |
| Gmail handoff fails | Check OAuth permissions and recipient address. |
| Webhook does not respond | Check workflow activation and URL. |
| Memory is lost | Reuse the same session ID. |

## 9. Security and Limitations

- Store API keys and OAuth credentials securely in n8n.
- Validate both order ID and customer email before retrieving order information.
- AI responses may be incorrect when retrieved information is incomplete.
- Cancellation requires human approval.
- Test the workflow before production deployment.

## 10. Project Structure

```text
AI-Customer-Support-Agent/
├── workflow.json
├── README.md
├── knowledge-base/
│   └── company_faq.pdf
└── data/
    └── orders.xlsx
