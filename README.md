# PeopleSearch.im for Cursor

Find B2B professionals and their verified work emails without leaving Cursor. This plugin connects Cursor's agent to the [PeopleSearch.im](https://peoplesearch.im/mcp) remote MCP server and adds four agent skills that tell it when and how to use it.

## What it adds

- **MCP server** `peoplesearch` (remote, Streamable HTTP, `https://peoplesearch.im/api/mcp`) with 26 tools, among them:
  - `people_search` and `find_people`: professionals who fit a plain-English description ("heads of talent at Series B fintechs in London") or exact filters, with their LinkedIn profiles.
  - `find_work_email` and `find_work_emails`: a verified work email for one person, or for a list of up to 25 people in one call.
  - `verify_email` and `verify_emails`: deliverability checks, up to 50 addresses a call.
  - `find_linkedin_profile`, `reverse_email_lookup`, `find_company_emails` and company and domain checks (tech stack, public contacts, open jobs, WHOIS age, MX/SPF/DMARC).
- **Skills** in `skills/`: `people-search`, `work-email-finder`, `linkedin-profile-enrichment` and `company-domain-intelligence`.

## Setup

Install the plugin, then ask the agent for people or emails. `people_search` and `company_search` work before any account is connected (up to 3 results a search, up to 10 searches a day). The first time a tool needs an account, Cursor opens a PeopleSearch.im sign-in (OAuth): a new account includes 10 free credits. Nothing to copy and no key to paste.

If your setup cannot use OAuth, create an API key at [peoplesearch.im/developers](https://peoplesearch.im/developers) and add it to the server entry in your MCP settings:

```json
{
  "mcpServers": {
    "peoplesearch": {
      "url": "https://peoplesearch.im/api/mcp",
      "headers": { "Authorization": "Bearer sk_sift_your_key" }
    }
  }
}
```

## Pricing

Searches and previews are free within their limits. Revealing a profile and finding an email spend credits, and a lookup that finds nothing is refunded. Credits come in one-time packs from $5 that are valid for 12 months, or a monthly plan; see [pricing](https://peoplesearch.im/pricing).

## Example prompts

- "Find 10 VPs of Engineering at Series B SaaS companies in Berlin and get their work emails."
- "Here is a CSV of names and companies: find a verified work email for each and add a column."
- "Who is behind jordan@acme.example?"
- "What does stripe.com run on, and which jobs does it have open?"

## Privacy and support

Data handling: [privacy policy](https://peoplesearch.im/legal/privacy). Anyone can ask to be removed from results at [peoplesearch.im/opt-out](https://peoplesearch.im/opt-out). Questions: hello@peoplesearch.im.

## License

MIT
