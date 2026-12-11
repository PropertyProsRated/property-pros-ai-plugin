# Property Pros AI

<img src="assets/icon.png" alt="Property Pros AI" width="96" height="96">

**The AI desk for real estate agents.** Property Pros AI is the connector for the Property Pros Rated real estate CRM. Connect it to Claude, ChatGPT, Grok, Cursor or any MCP client and ask about your leads, contacts, deals and tasks in plain words. Follow-up emails and texts are saved as drafts for you to review. The connector never sends them.

- Connector URL (remote MCP, Streamable HTTP): `https://crm.propertyprosrated.com/mcp`
- Sign-in: OAuth 2.0 with PKCE. Your client discovers it automatically from `https://crm.propertyprosrated.com/.well-known/oauth-protected-resource`.
- You need a Property Pros AI account. The connector only reads and changes your own account.

## Set up

**Claude / ChatGPT / Grok (chat apps):** add a custom connector and paste the connector URL above. Sign in when asked. Step-by-step guides: <https://propertyprosrated.com/ai-assistants/>

**Cursor, Claude Code and other MCP clients:** add this to your MCP config (also in `.mcp.json` in this repo):

```json
{
  "mcpServers": {
    "property-pros-ai": {
      "type": "http",
      "url": "https://crm.propertyprosrated.com/mcp"
    }
  }
}
```

## What you can ask

- "Who are my newest leads?"
- "Add a task to call the Maple St lead today."
- "Show my open deals."
- "Draft a follow-up to the buyer who asked about Saturday's showing."

## Tools (35)

Every tool has a title and read or write hints. Archive and draft tools need `confirm: true`.

| Area | Tools |
|---|---|
| Contacts and leads | contacts_list, contacts_get, contacts_create, contacts_update, contacts_archive, leads_list, leads_create, leads_update |
| Deals | deals_list, deals_get, deals_create, deals_update, deals_archive |
| Tasks | tasks_list, tasks_get, tasks_create, tasks_update, tasks_archive |
| Calendar | calendar_list, appointments_list, appointments_create |
| Conversations | conversations_list, messages_list, notes_list, notes_create, calls_list |
| Drafts (never sent) | email_send (saves an email draft), sms_draft (saves a text draft) |
| Account | reports_overview, account_plan |
| First-time setup | setup_status, setup_import_contacts, setup_create_pipeline, setup_create_drips, setup_activate_drips |

## Privacy and support

- Support: <https://crm.propertyprosrated.com/support> (info@aurum-transfers.com)
- Privacy policy: <https://crm.propertyprosrated.com/privacy>
- Terms of use: <https://crm.propertyprosrated.com/terms>
- Website: <https://propertyprosrated.com>

## Publisher

Aurum Transfers Limited, Ocho Rios P.O., St. Ann, Jamaica.

This repository holds only the connector listing and client configuration. It contains no application code and no credentials. License: MIT.

<!-- mcp-name: com.propertyprosrated/property-pros-ai -->
