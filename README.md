# 🤖 Automated Customer Inquiry Management Workflow (n8n + Google Gemini + Google Sheets)

> **Intermediate Task 26 – Week 1 Submission | CODIORA HOUSE (PRIVATE) LIMITED**
> An AI-powered n8n workflow that receives customer inquiries through a web form, classifies them with Google Gemini, generates a polite reply with AI, and stores everything in Google Sheets automatically.

---

## 📑 Table of Contents

1. [Project Overview](#1--project-overview)
2. [Task Requirements & How They Were Met](#2--task-requirements--how-they-were-met)
3. [Tech Stack](#3--tech-stack)
4. [Workflow Architecture](#4--workflow-architecture)
5. [Node-by-Node Explanation](#5--node-by-node-explanation)
   - [Node 1 – On form submission](#node-1--on-form-submission-form-trigger)
   - [Node 2 – Classify Inquiry](#node-2--classify-inquiry-basic-llm-chain)
   - [Node 3 – Google Gemini Chat Model](#node-3--google-gemini-chat-model-for-classify-inquiry)
   - [Node 4 – Generate Reply](#node-4--generate-reply-basic-llm-chain)
   - [Node 5 – Google Gemini Chat Model1](#node-5--google-gemini-chat-model1-for-generate-reply)
   - [Node 6 – Append row in sheet](#node-6--append-row-in-sheet-google-sheets)
6. [How Data Flows Between Nodes](#6--how-data-flows-between-nodes)
7. [Google Sheet Structure](#7--google-sheet-structure)
8. [Setup Guide (A to Z)](#8--setup-guide-a-to-z)
9. [Testing – 5 Different Inquiries](#9--testing--5-different-inquiries)
10. [Screenshots Walkthrough (Step 1 – Step 9)](#10--screenshots-walkthrough-step-1--step-9)
11. [Troubleshooting & Lessons Learned](#11--troubleshooting--lessons-learned)
12. [Possible Future Improvements](#12--possible-future-improvements)
13. [Repository Structure](#13--repository-structure)
14. [Author](#14--author)

---

## 1. 📌 Project Overview

Businesses receive many customer messages every day: price questions, order problems, general feedback. Reading, sorting and replying to each one manually is slow and error-prone.

This project automates the whole process:

1. A customer fills out a **"Contact Us" form** (Name, Email, Message).
2. The workflow sends the message to an **AI model (Google Gemini)**, which **classifies** it into one of three categories: **Sales**, **Support** or **General**.
3. A second AI call **writes a short, polite, professional reply** that fits the category.
4. The **timestamp, name, email, message, category and AI reply** are saved as a new row in **Google Sheets**, giving the team a clean, searchable log of all inquiries.

**Workflow name in n8n:** `Customer Inquiry Automation`
**Status:** ✅ Published and tested successfully

---

## 2. ✅ Task Requirements & How They Were Met

The original task brief is in [`screenshots/01-task-brief.png`](screenshots/01-task-brief.png).

| # | Requirement from the task | How it was implemented |
|---|---------------------------|------------------------|
| 1 | Set up an n8n or Make.com workflow | Built in **n8n Cloud** (workflow: *Customer Inquiry Automation*) |
| 2 | Create a form or webhook to receive customer inquiries | **n8n Form Trigger** node (`On form submission`) with a "Contact Us" form |
| 3 | Connect an AI model to analyze incoming messages | **Google Gemini Chat Model** connected to a **Basic LLM Chain** (`Classify Inquiry`) |
| 4 | Categorize inquiries (Sales, Support, General) | `Classify Inquiry` returns exactly one word: `Sales`, `Support` or `General` |
| 5 | Generate an appropriate response using AI | `Generate Reply` (second Basic LLM Chain + Gemini) writes a 3–5 sentence polite reply |
| 6 | Save inquiry, category and response in Google Sheets | **Google Sheets** node (`Append row in sheet`) adds a row per inquiry |
| 7 | Test with at least five different inquiries | Tested with 5 different inquiries covering Sales, Support and General (see [Section 9](#9--testing--5-different-inquiries)) |

**Expected deliverable:** *A working customer inquiry automation workflow with AI classification and Google Sheets integration.* ✔️ Delivered.

---

## 3. 🧰 Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n (Cloud)** | Workflow automation platform that connects all the steps |
| **n8n Form Trigger** | Hosts the public contact form and starts the workflow |
| **LangChain nodes in n8n** (Basic LLM Chain) | Sends prompts to the AI model and returns the answer |
| **Google Gemini (Chat Model)** | The AI "brain" used for classification and reply writing |
| **Google Sheets** | Database / log where every inquiry is stored |

---

## 4. 🏗️ Workflow Architecture

```mermaid
flowchart LR
    A["📝 On form submission<br/>(Form Trigger)"] -->|"Name, Email, Message"| B["🧠 Classify Inquiry<br/>(Basic LLM Chain)"]
    B -->|"text = Sales / Support / General"| C["✉️ Generate Reply<br/>(Basic LLM Chain)"]
    C -->|"text = AI reply"| D["📊 Append row in sheet<br/>(Google Sheets)"]
    M1["Google Gemini Chat Model"] -.->|"AI model"| B
    M2["Google Gemini Chat Model1"] -.->|"AI model"| C
```

**In plain words:**

```
Customer fills form
        │
        ▼
 [On form submission]  ── captures Name, Email, Message, submittedAt, formMode
        │
        ▼
 [Classify Inquiry]    ◄── Gemini Chat Model   → outputs: "Sales" / "Support" / "General"
        │
        ▼
 [Generate Reply]      ◄── Gemini Chat Model1  → outputs: a polite reply message
        │
        ▼
 [Append row in sheet] ── saves Timestamp, Name, Email, Message, Category, AI Response
```

The solid arrows are the **main data flow**. The dotted connections underneath the LLM Chain nodes are the **AI model connections** (sub-nodes that give each chain its language model).

---

## 5. 🔍 Node-by-Node Explanation

The workflow has **6 nodes**: 4 main nodes in the flow, plus 2 AI model sub-nodes.

### Node 1 – `On form submission` (Form Trigger)

| | |
|---|---|
| **Node type** | n8n Form Trigger |
| **Role** | The **starting point** (trigger). It creates a hosted web form and starts the workflow every time someone submits it. |
| **Screenshot** | [`02-contact-form-filled.png`](screenshots/02-contact-form-filled.png), [`03-form-submitted.png`](screenshots/03-form-submitted.png) |

**Why this node was used:**
The task requires "a form or webhook to receive customer inquiries". The Form Trigger is the easiest option because n8n automatically builds and hosts a professional-looking form, so no separate website or HTML is needed. Every submission instantly triggers the rest of the workflow.

**Configuration / fields explained:**

| Setting | Value used | Explanation |
|---------|-----------|-------------|
| **Form Title** | `Contact Us` | The heading shown at the top of the form. |
| **Form Description** | *"Have a question? Send us a message and our team will get back to you shortly."* | Helper text under the title so customers know what the form is for. |
| **Field 1 – Name** | Type: Text, **Required** | The customer's name. Used later to personalize the AI reply ("Hi Ali Khan"). |
| **Field 2 – Email** | Type: Email, **Required** | The customer's email address. Stored in the sheet so the team can follow up. Using the *Email* type gives built-in format validation. |
| **Field 3 – Message** | Type: Textarea, **Required** | The actual inquiry text. This is the data the AI classifies and answers. |
| **Submit button** | `Submit` | Sends the form data into the workflow. |
| **Respond When / Completion message** | *"Form Submitted – Thank you! We have received your message and will reply to you soon."* | The confirmation page the customer sees after submitting. |

> The red asterisk (`*`) next to each label in the form means the field is **required**, so the form cannot be submitted with empty values.

**Output of this node** (one item per submission):

| Output field | Example value | Meaning |
|--------------|---------------|---------|
| `Name` | `Ali Khan` | Value typed in the Name field |
| `Email` | `alikhan42@gmail.com` | Value typed in the Email field |
| `Message` | `Hi, what is the price of your premium package?` | The customer's inquiry |
| `submittedAt` | `2026-12-05T03:05:47.122+05:00` | Date and time of submission (added automatically by n8n) |
| `formMode` | `test` | Shows whether the form was opened via the **Test URL** (`test`) or the **Production URL** (`production`) |

**Test URL vs Production URL:** While building, n8n gives a *test URL* (`/form-test/...`) that works only when you click **Execute workflow**, and shows the banner *"This is a test version of your form"* (visible in screenshot 03). After the workflow is **Published**, the *production URL* (`/form/...`) works 24/7 without opening the editor.

---

### Node 2 – `Classify Inquiry` (Basic LLM Chain)

| | |
|---|---|
| **Node type** | Basic LLM Chain (`@n8n/n8n-nodes-langchain.chainLlm`) |
| **Role** | Reads the customer's message and decides the **category**: `Sales`, `Support` or `General`. |
| **Screenshot** | [`04-classify-inquiry-node.png`](screenshots/04-classify-inquiry-node.png) |

**Why this node was used:**
A Basic LLM Chain is the simplest way in n8n to send a single prompt to an AI model and receive a text answer. Classification only needs one question and one answer, so a full "AI Agent" (with tools and memory) would be unnecessary and slower.

**Configuration / fields explained:**

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Source for Prompt (User Message)** | `Define below` | Means the prompt is written manually inside this node (instead of being taken automatically from a previous node's chat input). |
| **Prompt (User Message)** | See prompt below | The instruction given to Gemini. It contains a fixed text part and a dynamic part (`{{ ... }}`). |
| **Require Specific Output Format** | **OFF** | We only need a plain one-word text answer, so no structured JSON parser is required. |
| **Model** (sub-node) | `Google Gemini Chat Model` | The AI model that actually answers the prompt (see Node 3). |

**The prompt (as used in the workflow):**

```text
You are a customer inquiry classifier for a business. Read the customer
message below and classify it into exactly ONE of these categories:

- Sales: questions about pricing, packages, products, quotes, purchases or demos.
- Support: problems, complaints, order issues, delays, refunds or technical help.
- General: feedback, thanks, office timings, location or general info.

Customer message: {{ $('On form submission').item.json.Message }}

Reply with one word only.
```

> 📝 *The beginning of the prompt is partially hidden in the screenshot (it is a scrollable box); the visible parts are the classifier role, the "office timings, location or general info" line, the customer message expression and "Reply with one word only." The wording above reflects that logic.*

**Important parts explained:**

- **`{{ $('On form submission').item.json.Message }}`** is an **n8n expression** (shown in green inside the editor).
  - `$('On form submission')` → "go to the node named *On form submission*"
  - `.item` → "take the matching item (the same customer submission)"
  - `.json.Message` → "read the field called *Message* from its JSON data"
  - Result: the real customer message is inserted into the prompt at run time.
- **"Reply with one word only."** forces the AI to output just `Sales`, `Support` or `General`. This keeps the output clean so it can be saved directly in the sheet without extra text cleaning.

**Input:** the form data from Node 1 (Name, Email, Message, submittedAt, formMode).
**Output (JSON):**

```json
[
  { "text": "Sales" }
]
```

The AI answer is always returned in a field named **`text`**.

---

### Node 3 – `Google Gemini Chat Model` (for Classify Inquiry)

| | |
|---|---|
| **Node type** | Google Gemini Chat Model (AI language-model sub-node) |
| **Role** | Provides the **language model** used by `Classify Inquiry`. |
| **Connection** | Attached to the **Model** input at the bottom of `Classify Inquiry` (dotted line in the canvas). |

**Why this node was used:**
LLM Chain nodes do not contain an AI by themselves. They need a chat-model sub-node that supplies the actual AI. Google Gemini was chosen because it is powerful, fast, and offers a free tier that is suitable for learning and testing.

**Configuration:**

| Setting | Explanation |
|---------|-------------|
| **Credential** | *Google Gemini (PaLM) API* credential containing the API key generated from **Google AI Studio**. |
| **Model** | A Gemini chat model (e.g. a Flash model) selected from the dropdown. Flash models are fast and cheap, ideal for short classification tasks. |

> The red asterisk next to the word **Model** on the `Classify Inquiry` node means a model connection is **mandatory**, without it the node cannot run.

---

### Node 4 – `Generate Reply` (Basic LLM Chain)

| | |
|---|---|
| **Node type** | Basic LLM Chain |
| **Role** | Writes a **short, polite, professional reply** to the customer, based on their name, their message and the category chosen in the previous step. |
| **Screenshot** | [`06-generate-reply-node.png`](screenshots/06-generate-reply-node.png) |

**Why this node was used:**
The task requires an "appropriate response using AI". A second, separate chain keeps the logic clean: the first chain *understands* (classifies), the second chain *writes*. Separating the two jobs gives better, more predictable results than asking one prompt to do both.

**Configuration / fields explained:**

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Source for Prompt (User Message)** | `Define below` | Prompt is typed manually in the node. |
| **Prompt (User Message)** | See prompt below | Instructions + dynamic customer data. |
| **Require Specific Output Format** | **OFF** | The reply is free text; no JSON structure needed. |
| **Model** (sub-node) | `Google Gemini Chat Model1` | The AI model for this chain (see Node 5). |

**The prompt (as used in the workflow):**

```text
You are a friendly customer service assistant.
Write a short, polite reply (3 to 5 sentences) to this customer.

Customer name: {{ $('On form submission').item.json.Name }}
Customer message: {{ $('On form submission').item.json.Message }}
Category: {{ $('Classify Inquiry').item.json.text }}

Sign off as "Customer Care Team".
```

> 📝 *Only the first lines of the prompt are visible in the screenshot. The remaining lines follow the same pattern and match the generated output (greeting with the customer's name, 3–5 sentences, signed "Best regards, Customer Care Team").*

**Important parts explained:**

- **Customer name** is inserted so the AI starts with a personal greeting (*"Hi Ali Khan,"*).
- **Customer message** lets the AI respond to the real question.
- **Category** (from `Classify Inquiry`) tells the AI what tone and content to use: a Sales inquiry gets a "our sales team will contact you with details" style reply, a Support inquiry gets an apology and assurance, a General inquiry gets a friendly thank-you.
- **"3 to 5 sentences"** keeps the reply short and consistent.

**Input panel (left side in the screenshot):** this node can see data from **both** previous nodes:
- `Classify Inquiry` → `text: Sales`
- `On form submission` → Name, Email, Message, etc.

**Output (JSON):**

```json
[
  {
    "text": "Hi Ali Khan,\n\nThank you for your interest in our premium package! Our sales team would be delighted to provide you with all the details you need. They will be in touch shortly with comprehensive information, including pricing.\n\nBest regards,\nCustomer Care Team"
  }
]
```

`\n` means a new line. When the text is saved to Google Sheets, these become real line breaks (visible in the sheet screenshot).

---

### Node 5 – `Google Gemini Chat Model1` (for Generate Reply)

| | |
|---|---|
| **Node type** | Google Gemini Chat Model (AI language-model sub-node) |
| **Role** | Provides the language model used by `Generate Reply`. |
| **Connection** | Attached to the **Model** input of `Generate Reply`. |

**Why a second model node?**
Each LLM Chain needs its own model connection. Both nodes use the same Gemini credential, but keeping them separate lets you later change one (for example, use a more powerful model for writing replies and a cheaper one for classification) without affecting the other. The `1` in the name is added automatically by n8n to avoid duplicate names.

---

### Node 6 – `Append row in sheet` (Google Sheets)

| | |
|---|---|
| **Node type** | Google Sheets |
| **Role** | **Stores** every inquiry, its category and the AI-generated reply as a **new row** in a Google Sheet. |
| **Screenshots** | [`08-append-row-node.png`](screenshots/08-append-row-node.png), [`10-google-sheet-results.png`](screenshots/10-google-sheet-results.png) |

**Why this node was used:**
The task requires the data to be saved in Google Sheets. Sheets works like a simple database that non-technical staff (sales and support teams) can open, filter and sort immediately.

**Configuration / fields explained:**

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Credential** | `Google Sheets account` | OAuth2 connection that allows n8n to read and write the user's Google Sheets. |
| **Resource** | `Sheet Within Document` | We want to work with a sheet (tab) inside a spreadsheet file, not with the whole file. |
| **Operation** | `Append Row` | Adds a **new row at the bottom** each time, so older inquiries are never overwritten. |
| **Document** | `From list` → `Customer Inquirtes` | The Google Spreadsheet file, chosen from the account's file list. |
| **Sheet** | `From list` → `Sheet1` | The tab inside the spreadsheet where rows are added. |
| **Mapping Column Mode** | `Map Each Column Manually` | Each sheet column is connected manually to a specific value (more control than auto-mapping). |

**Column mapping (what goes into which column):**

| Sheet column | Value placed in it | Where the value comes from |
|--------------|-------------------|----------------------------|
| **Timestamp** | Date & time of the run | Current time (n8n `$now`) |
| **Name** | `Ali Khan` | `On form submission` → `Name` |
| **Email** | `alikhan42@gmail.com` | `On form submission` → `Email` |
| **Message** | `Hi, what is the price of your premium package?` | `On form submission` → `Message` |
| **Category** | `Sales` | `Classify Inquiry` → `text` |
| **AI Response** | `Hi Ali Khan, Thank you for your interest...` | `Generate Reply` → `text` (the node's direct input) |

Typical expressions used for the mapping:

```text
Timestamp   : {{ $now }}
Name        : {{ $('On form submission').item.json.Name }}
Email       : {{ $('On form submission').item.json.Email }}
Message     : {{ $('On form submission').item.json.Message }}
Category    : {{ $('Classify Inquiry').item.json.text }}
AI Response : {{ $json.text }}
```

**Output of this node (JSON, from screenshot 08):**

```json
[
  {
    "Timestamp": "2026-12-05T03:10:51.599+05:00",
    "Name": "Ali Khan",
    "Email": "alikhan42@gmail.com",
    "Message": "Hi, what is the price of your premium package?",
    "Category": "Sales",
    "AI Response": "Hi Ali Khan,\n\nThank you for your interest in our premium package! ..."
  }
]
```

The green message **"Node executed successfully"** confirms that the row was written to the sheet.

---

## 6. 🔄 How Data Flows Between Nodes

In n8n, every node receives **items** (JSON objects) from the previous node, does its job, and passes new items to the next node. The number on each connecting line (for example **"1 item"**) shows how many items travelled through that connection.

### Step-by-step data journey (using the example inquiry)

**① Customer → `On form submission`**

```json
{
  "Name": "Ali Khan",
  "Email": "alikhan42@gmail.com",
  "Message": "Hi, what is the price of your premium package?",
  "submittedAt": "2026-12-05T03:05:47.122+05:00",
  "formMode": "test"
}
```

**② `On form submission` → `Classify Inquiry`**
The chain receives the item above. Its prompt pulls out only the `Message` field using the expression `{{ $('On form submission').item.json.Message }}` and sends it to Gemini.
Gemini answers with one word, so the node outputs:

```json
{ "text": "Sales" }
```

**③ `Classify Inquiry` → `Generate Reply`**
The incoming item is `{ "text": "Sales" }`. The Generate Reply prompt uses **both** this category and the original form data (name + message), reading the form data again with `$('On form submission')`. Gemini writes the reply, so the node outputs:

```json
{ "text": "Hi Ali Khan,\n\nThank you for your interest in our premium package! ..." }
```

**④ `Generate Reply` → `Append row in sheet`**
The incoming item only contains the reply (`text`). The Google Sheets node therefore **combines** data from several places:

| Needed value | Taken from |
|--------------|-----------|
| AI Response | the direct input (`$json.text` from `Generate Reply`) |
| Category | `$('Classify Inquiry')` |
| Name, Email, Message | `$('On form submission')` |
| Timestamp | current time |

It then appends one row to the sheet and outputs the saved row.

### Key concept: referencing earlier nodes

Every node only *directly* receives the output of the node right before it. To reach older data, n8n lets you reference any earlier node by its **name**:

```text
$('Node Name').item.json.fieldName
```

That is why the **node names must stay exactly the same**. If you rename `Classify Inquiry`, the expressions pointing to it must be updated too. n8n automatically matches the correct item from the earlier node (called *paired items*), so each reply is always linked to the right customer even when many submissions arrive.

### The AI-model connections (dotted lines)

The two Gemini nodes are not part of the main flow. They are attached to the **Model** socket of the chain nodes. Whenever a chain runs, it sends its prompt through this connection to Gemini and receives the answer back. In the screenshots, the green tick on a Gemini node shows it was used during that execution (see screenshots 05 and 07 where the tick moves from the first Gemini node to the second as the workflow progresses).

---

## 7. 📊 Google Sheet Structure

**Spreadsheet name:** `Customer Inquirtes` **Tab:** `Sheet1`

| Column | Header | Content |
|--------|--------|---------|
| A | `Timestamp` | When the inquiry was processed |
| B | `Name` | Customer's name |
| C | `Email` | Customer's email |
| D | `Message` | Original inquiry text |
| E | `Category` | `Sales` / `Support` / `General` |
| F | `AI Response` | Reply generated by Gemini |

> ⚠️ **Important:** The column headers in row 1 must be typed **exactly** as above (watch for extra spaces and capital letters). n8n matches columns by header name. If a header does not match, the data will not be placed in the right column.

Result screenshot: [`10-google-sheet-results.png`](screenshots/10-google-sheet-results.png)

---

## 8. 🛠️ Setup Guide (A to Z)

### Prerequisites
- An **n8n** account (n8n Cloud free trial or self-hosted)
- A **Google account** (for Google Sheets)
- A **Google Gemini API key** (free from [Google AI Studio](https://aistudio.google.com/))

### Step 1 – Create the Google Sheet
1. Open Google Sheets and create a new spreadsheet named `Customer Inquirtes` (or any name you like).
2. In **Row 1** of `Sheet1`, type these headers: `Timestamp`, `Name`, `Email`, `Message`, `Category`, `AI Response`.

### Step 2 – Get a Gemini API key
1. Go to **Google AI Studio** → *Get API key* → *Create API key*.
2. Copy the key and keep it safe (never upload it to GitHub).

### Step 3 – Create the workflow in n8n
1. In n8n click **Create workflow** and name it **Customer Inquiry Automation**.

### Step 4 – Add the Form Trigger
1. Click **Add first step** → search **On form submission**.
2. Set **Form Title** = `Contact Us`.
3. Set **Form Description** = `Have a question? Send us a message and our team will get back to you shortly.`
4. Add 3 fields, all marked **Required**: `Name` (Text), `Email` (Email), `Message` (Textarea).
5. Under options, set the completion message: *Form Submitted – Thank you! We have received your message and will reply to you soon.*

### Step 5 – Add the Classify Inquiry node
1. Click **+** after the trigger → search **Basic LLM Chain** → rename it to `Classify Inquiry`.
2. Set **Source for Prompt** to `Define below` and paste the classification prompt from [Node 2](#node-2--classify-inquiry-basic-llm-chain).
3. Under **Model**, click **+** and choose **Google Gemini Chat Model**.
4. Create the **Google Gemini (PaLM) API** credential with your API key and pick a Gemini model.

### Step 6 – Add the Generate Reply node
1. Add another **Basic LLM Chain**, rename it to `Generate Reply`.
2. Paste the reply-writing prompt from [Node 4](#node-4--generate-reply-basic-llm-chain).
3. Attach another **Google Gemini Chat Model** (reuse the same credential).

### Step 7 – Add the Google Sheets node
1. Add **Google Sheets** → action **Append row in sheet**.
2. Sign in with Google (OAuth2) to create the **Google Sheets account** credential.
3. Set **Resource** = `Sheet Within Document`, **Operation** = `Append Row`.
4. Select your **Document** and **Sheet** `From list`.
5. Set **Mapping Column Mode** = `Map Each Column Manually` and fill all 6 columns using the expressions from [Node 6](#node-6--append-row-in-sheet-google-sheets).

### Step 8 – Test
1. Click **Execute workflow**, open the test form URL, fill in the form and submit.
2. Check that every node shows a green tick and a new row appears in Google Sheets.

### Step 9 – Publish
1. Click **Publish** (top-right). The status changes to **Published**.
2. Use the **Production URL** of the form to receive real inquiries 24/7.

### Importing the workflow JSON (optional)
If the exported file `workflow/customer-inquiry-automation.json` is present in this repository:
1. In n8n → **Workflows** → **⋯** → **Import from file**.
2. Select the JSON file.
3. Re-connect your own credentials (Gemini API key and Google Sheets account). Credentials are **not** included in exports for security reasons.
4. Select your own Google Sheet in the Sheets node.

---

## 9. 🧪 Testing – 5 Different Inquiries

The workflow was tested with **five different inquiries** covering all three categories. Results are stored in the Google Sheet ([screenshot](screenshots/10-google-sheet-results.png)).

| # | Customer | Inquiry (summary) | Detected Category | AI Reply (summary) |
|---|----------|-------------------|-------------------|--------------------|
| 1 | Ali Khan | "Hi, what is the price of your premium package?" | **Sales** | Thanks for the interest; sales team will share pricing details |
| 2 | Mudasir | Price of the premium package | **Sales** | Thanks for the interest; sales team will provide all details |
| 3 | Fareed | Placed an order and has not received an update | **Support** | Apologizes for the delay and assures the support team will help |
| 4 | Zeeshan | Just wanted to say thanks, quick service experience | **General** | Thanks the customer and is happy about the good experience |
| 5 | Ali Khan (final run, 5 Dec) | "Hi, what is the price of your premium package?" | **Sales** | Personalized reply, row saved successfully (screenshot 08/09) |

**Result:** ✅ All inquiries were classified correctly and all replies were generated and saved in Google Sheets. The AI also produced a slightly different reply each time, even for the same question, which is normal behaviour for generative AI.

---

## 10. 🖼️ Screenshots Walkthrough (Step 1 – Step 9)

### Step 1 – Task brief
The assignment: *Intermediate Task 26 – Automated Customer Inquiry Management Workflow*.

![Task brief](screenshots/01-task-brief.png)

### Step 2 – Contact form filled in (Form Trigger)
The customer enters Name, Email and Message. The three red `*` marks show required fields.

![Contact form](screenshots/02-contact-form-filled.png)

### Step 3 – Form submitted successfully
After pressing **Submit**, the customer sees the confirmation message. The orange banner *"This is a test version of your form"* appears because the test URL was used.

![Form submitted](screenshots/03-form-submitted.png)

### Step 4 – `Classify Inquiry` node
**Left (Input):** data from the form (Name, Email, Message, submittedAt, formMode).
**Middle (Parameters):** the prompt with the `{{ $('On form submission').item.json.Message }}` expression and the Gemini model.
**Right (Output):** `"text": "Sales"`. This is the AI's classification.

![Classify Inquiry](screenshots/04-classify-inquiry-node.png)

### Step 5 – Workflow after the classification step
The first two nodes and the first Gemini model show green ticks. `Generate Reply` and the Sheets node are still grey (not executed yet). The line between `Classify Inquiry` and `Generate Reply` shows **1 item**.

![Workflow after classification](screenshots/05-workflow-classify-executed.png)

### Step 6 – `Generate Reply` node
**Left (Input):** receives `text: Sales` from `Classify Inquiry` and can also access `On form submission`.
**Middle:** prompt for a friendly customer service assistant.
**Right (Output):** the generated 3–5 sentence reply addressed to *Ali Khan*.

![Generate Reply](screenshots/06-generate-reply-node.png)

### Step 7 – Workflow after the reply is generated
`Generate Reply` and the second Gemini model (`Google Gemini Chat Model1`) now have green ticks. Only the Google Sheets node remains.

![Workflow after reply](screenshots/07-workflow-generate-executed.png)

### Step 8 – `Append row in sheet` node
**Left (Input):** reply text from `Generate Reply` (plus access to earlier nodes).
**Middle:** Google Sheets credential, *Append Row* operation, document `Customer Inquirtes`, sheet `Sheet1`, manual column mapping.
**Right (Output):** the saved row with Timestamp, Name, Email, Message, Category and AI Response, plus **"Node executed successfully"**.

![Append row](screenshots/08-append-row-node.png)

### Step 9 – Complete workflow executed successfully
All four main nodes and both AI model nodes show green ticks. Every connection shows **1 item**. Status: **Published**.

![Full workflow success](screenshots/09-workflow-full-success.png)

### Final result – Google Sheet with saved inquiries
Each inquiry is stored with its category and AI-generated reply.

![Google Sheet results](screenshots/10-google-sheet-results.png)

---

## 11. 🩺 Troubleshooting & Lessons Learned

| Problem | Cause | Solution |
|---------|-------|----------|
| Form URL does not respond | Test URL only works while *Execute workflow* is waiting | Click **Execute workflow** first, or **Publish** the workflow and use the Production URL |
| `Classify Inquiry` shows a red error about the Model | No AI model attached | Connect a **Google Gemini Chat Model** to the **Model** socket |
| Google Sheets data lands in the wrong column or stays empty | Header text in row 1 does not match the mapping (extra space, different spelling) | Make headers identical to the column names in n8n (e.g. `Name`, not `Name `) |
| Category comes back with extra words or punctuation | Prompt not strict enough | Keep the line *"Reply with one word only."* |
| Expression shows `undefined` | A node was renamed after the expression was written | Update the node name inside `$('...')` |
| Gemini API quota / 429 error | Free-tier rate limit reached | Wait a minute, or use a lighter model or a paid key |
| Google Sheets authentication error | OAuth token expired | Re-connect the Google Sheets credential |

**Lessons learned**
- Splitting the job into two LLM calls (classify, then reply) gives cleaner and more reliable output.
- Clear prompts with strict output rules ("one word only") make AI output easy to automate.
- Expressions like `$('Node Name').item.json.field` allow any node to use data from earlier nodes.
- Testing node by node (Execute step) makes debugging much faster.

---

## 12. 🚀 Possible Future Improvements

- **Send the AI reply by email** to the customer automatically (Gmail / SMTP node).
- Add a **Switch / IF node** to route Sales inquiries to the sales team and Support inquiries to the support team (for example by Slack or Telegram notification).
- Add an **"Unknown / Spam"** category and ignore spam.
- Add a **human approval step** before replies are sent.
- Add a **priority / sentiment** column (urgent, angry, happy).
- Add **error handling** (Error Trigger workflow) to notify the admin if a step fails.
- Build a **dashboard** from the Google Sheet (Looker Studio) to track inquiry volume per category.

---

## 13. 📁 Repository Structure

```
n8n-week1-task/
├── README.md                                  ← This documentation
├── workflow/
│   └── customer-inquiry-automation.json       ← Exported n8n workflow (add your export here)
└── screenshots/
    ├── 01-task-brief.png
    ├── 02-contact-form-filled.png
    ├── 03-form-submitted.png
    ├── 04-classify-inquiry-node.png
    ├── 05-workflow-classify-executed.png
    ├── 06-generate-reply-node.png
    ├── 07-workflow-generate-executed.png
    ├── 08-append-row-node.png
    ├── 09-workflow-full-success.png
    └── 10-google-sheet-results.png
```

> 🔒 **Security note:** API keys and OAuth tokens are **not** stored in this repository. n8n does not include credentials in exported workflow JSON files.

---

## 14. 👤 Author

**Name:** _Your Name Here_
**Role:** Intern, CODIORA HOUSE (PRIVATE) LIMITED
**Task:** Intermediate Task 26 – Automated Customer Inquiry Management Workflow (Week 1)

*CODIORA HOUSE | Our Code Builds Your Vision*
