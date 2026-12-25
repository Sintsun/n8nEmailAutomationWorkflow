# n8n email automation workflow

An n8n workflow that watches a Gmail inbox, sorts each new email into one of ten categories with xAI Grok, and saves it as a row in a Notion database. It suits anyone who wants a searchable, categorised log of incoming mail. The prompt, the categories and the Notion column names are in Traditional Chinese.

![n8n canvas: Gmail Trigger, Date & Time, appendix, Basic LLM Chain with the Grok model and output parser, then Notion](images/n8nworkflow.png)

## How it works

```mermaid
flowchart LR
  gmail["Gmail Trigger<br/>polls every minute"]
  date["Date & Time<br/>formats the date"]
  appendix["appendix<br/>checks attachments"]
  chain["Basic LLM Chain<br/>picks a category"]
  notion["Notion<br/>creates a page"]
  grok["xAI Grok<br/>grok-3-mini"]
  parser["Structured<br/>Output Parser"]
  db[("Notion<br/>email database")]

  gmail --> date --> appendix --> chain --> notion --> db
  grok -.->|"model"| chain
  parser -.->|"JSON shape"| chain
```

1. **Gmail Trigger** checks the inbox every minute and starts the workflow when mail arrives.
2. **Date & Time** turns Gmail's `internalDate` (milliseconds) into an ISO 8601 string.
3. **appendix** sets `hasAttachment` by looking for a file name in the message parts.
4. **Basic LLM Chain** sends the subject and Gmail's short snippet to Grok, which answers `{"category": "..."}`. The full email body is not sent.
5. **Notion** creates one page that combines the original email, the date, the attachment flag and the category.

The result in Notion looks like this:

![Table with the columns title, sender, date, category, attachment and content, filled with three invented emails](images/notion-example-synthetic.png)

*Illustration with invented emails.*

## Categories

The prompt asks for keyword matching: for example, "緊急" (urgent) maps to 高優先級 and "會議" (meeting) maps to 會議相關. Anything unclear becomes 其他.

| Category | Meaning | Category | Meaning |
| --- | --- | --- | --- |
| 高優先級 | High priority | 個人 | Personal |
| 會議相關 | Meetings | 財務相關 | Finance |
| 工作 | Work | 項目更新 | Project updates |
| 其他 | Other | 社交媒體 | Social media |
| 廣告 | Advertising | 垃圾郵件 | Spam |

To change the list, edit the prompt in **Basic LLM Chain** and the options of the Notion select column together.

## Notion database

Create a database with these properties. The names and types must match, because the **Notion** node refers to them directly.

| Property | Type | Filled from |
| --- | --- | --- |
| Title column (標題 in the author's database) | Title | Email subject |
| `寄件者` | Text | Sender (`From`) |
| `內容` | Text | Gmail snippet |
| `日期` | Date | Date & Time, in the `Asia/Hong_Kong` time zone |
| `附件` | Checkbox | `hasAttachment` from appendix |
| `分類` | Select | Category chosen by Grok |

## Requirements

- A self-hosted n8n. The workflow was documented with version 1.98.1 or later.
- Node.js, if you install n8n with npm.
- A Google Cloud project with the Gmail API enabled and an OAuth 2.0 client.
- An xAI API key.
- A Notion integration that has access to the database.

The Grok model node ships with n8n, so no community node is needed.

## Setup

1. Install and start n8n:

   ```bash
   npm install n8n -g
   n8n
   ```

2. Prepare the three accounts:

   | Service | Steps | n8n credential |
   | --- | --- | --- |
   | Gmail | In the [Google Cloud Console](https://console.cloud.google.com/), enable the Gmail API and create an OAuth 2.0 client | Gmail OAuth2 |
   | xAI | Create an API key at [x.ai/api](https://x.ai/api) | xAI |
   | Notion | Create an integration at [My integrations](https://www.notion.so/my-integrations), copy its secret, then share the database with the integration | Notion API |

3. In n8n, create a workflow, choose **Import from File** and select [n8nEmailAutomationWorkflow.json](n8nEmailAutomationWorkflow.json).

4. Select your own credentials in **Gmail Trigger**, **xAI Grok Chat Model** and **Notion**. The export only keeps references to the author's credentials.

5. In **Notion**, choose your own database. The export still points to the original one.

6. Send yourself a few test emails, such as "Urgent meeting" and "20% discount", run the workflow, and check the new rows.

7. Activate the workflow.

## Node reference

| Node | Type | Settings that matter |
| --- | --- | --- |
| Gmail Trigger | Trigger | Polls every minute, no filters, simplified output |
| Date & Time | Code | Reads `internalDate`, returns `formattedDate` |
| appendix | Code | Reads `payload.parts`, returns `hasAttachment`; returns `false` on any error |
| Basic LLM Chain | AI chain | Prompt uses `Subject` and `snippet` from Gmail Trigger |
| xAI Grok Chat Model | Model | `grok-3-mini` |
| Structured Output Parser | Parser | Example shape `{"category": "分類標籤"}` |
| Notion | Action | Creates a database page |

## Known limitations

These come from reading the exported workflow and running its two code nodes on sample values.

- **Dates are saved eight hours early.** **Date & Time** takes the UTC time and labels it `+08:00`. An email received at 09:30 in Hong Kong becomes `01:30+08:00`. Replace the code with:

  ```js
  const ms = parseInt($input.first().json.internalDate);
  const hk = new Date(ms + 8 * 60 * 60 * 1000);
  return {
    formattedDate: hk.toISOString().replace('Z', '+08:00')
  };
  ```

- **The attachment box stays empty.** With simplified output, the trigger asks Gmail for headers only, so `payload.parts` is missing and `hasAttachment` is always `false`. To detect attachments, turn **Simplify** off in **Gmail Trigger**, look at the fields it then returns, and update the expressions in the later nodes to match.
- **Only the first email of each poll is saved.** Both code nodes use `.first()` and return one item. If two emails arrive within the same minute, the second is skipped. To handle every email, set both nodes to **Run Once for Each Item**, then read `$json.internalDate` in **Date & Time** and `$('Gmail Trigger').item.json.payload` in **appendix**.
- **Email text goes to outside services.** Subjects and snippets are sent to xAI, and those plus the sender are stored in Notion. Add a filter to **Gmail Trigger** if some mail should stay out.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Invalid date error | **Date & Time** needs `internalDate` from the trigger. Look at the trigger's output |
| Everything is classified as 其他 | Check that `Subject` and `snippet` contain text, then add keyword rules to the prompt |
| Notion reports a missing property | A column name or type differs from the [table above](#notion-database) |
| Notion cannot find the database | The database is not shared with your integration, or the node still points to the original one |

## Repository files

```text
.
├── n8nEmailAutomationWorkflow.json      n8n workflow export
├── images/
│   ├── n8nworkflow.png                  canvas screenshot
│   └── notion-example-synthetic.png     Notion table with invented emails
└── README.md
```

## Contributing

Forks, issues and pull requests are welcome.
