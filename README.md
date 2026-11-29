# Unread Email Summariser

An n8n workflow that fetches up to five unread Gmail messages, creates a one-line summary for each with an OpenAI chat model, combines the summaries, and emails the result to the account owner.

## Workflow

```text
Manual Trigger
  → Gmail: Get Many messages
  → AI Agent + OpenAI Chat Model
  → Aggregate summaries
  → Gmail: Send one email
```

The workflow is hosted on Hostinger n8n and runs manually. It is named **Unread Email Summariser**.

## Node configuration

### 1. Manual Trigger

Starts a run when **Execute workflow** is clicked.

### 2. Gmail: Get Many messages

- Resource: **Message**
- Operation: **Get Many**
- Return All: **Off**
- Limit: **5**
- Simplify: **On**
- Filter: **Read Status → Unread**
- Credential: the connected Gmail credential saved in n8n

### 3. AI Agent

The Agent processes each Gmail item and returns one summary line. It uses an OpenAI Chat Model. A Think Tool is connected to satisfy the AI Agent node's tool requirement in this n8n version; it may not be called during a simple summary run. Memory is not required.

The Gmail output uses capitalized field names for sender and subject, so the prompt expressions must match that casing:

- Sender: `{{ $json.From }}`
- Subject: `{{ $json.Subject }}`
- Preview: `{{ $json.snippet }}`

Suggested prompt:

```text
Write exactly one line of 20 words maximum describing this email.
Start with the sender's name from the From field, followed by a colon.
Then give a concise summary using only the subject and preview.
If no sender name is available, use the sender's email address.
After the colon, do not repeat the sender's name.
If the email addresses the recipient by name, refer to them as "you".
No greeting, heading, bullets, or extra text.

From: {{ $json.From }}
Subject: {{ $json.Subject }}
Preview: {{ $json.snippet }}
```

### 4. Aggregate

- Aggregate mode: **Individual Fields**
- Input Field Name: `output`

This gathers the Agent's outputs into a list for one email.

### 5. Gmail: Send

- Resource: **Message**
- Operation: **Send**
- To: the account owner's own Gmail address
- Subject: `Your 5 unread emails`
- Email Type: **Text**
- Message expression: `{{ $json.output.join('\n\n') }}`
- Append n8n Attribution: **Off**

The two newline characters place a blank line between summaries.

## Run the workflow

1. Confirm the Gmail and OpenAI credentials are connected in n8n.
2. Review the recipient address in the Gmail Send node.
3. Click **Execute workflow**.
4. Check the execution results and the email received in your inbox.

A run can send email subject, sender, and preview information from up to five unread messages to OpenAI for summarization. Avoid processing messages whose content you do not want to send to the configured model provider.

## Expected result

One email with subject **Your 5 unread emails**, containing up to five separate lines. Each line starts with the sender name (or address when no name is available), followed by a concise summary of the message.

## Credentials and sharing

Credentials are stored in n8n's credential manager. Do not put Gmail passwords, OAuth client secrets, OpenAI API keys, or private email content in this README or in a public workflow export. The workflow export may contain credential references; review it before sharing.

## Assignment deliverables

The assignment asks for screenshots of the workflow canvas and the summary email, an exported workflow JSON pushed to GitHub, and a screen recording of a workflow run for the community. Review screenshots and exports for private email data before sharing them.
