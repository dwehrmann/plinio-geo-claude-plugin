# plinio GEO for Claude

Order and review SEO and GEO blog articles for your practice, law firm or business website with your plinio GEO account, directly in a conversation with Claude.

plinio GEO writes expert articles for the websites of medical and dental practices, law and tax firms and local businesses. Topics come from the questions people actually ask Google and AI assistants. Every article follows the guidelines stored in your account, links relevant pages of your website and is reviewed editorially. Nothing is published without your approval in the plinio dashboard.

## What the plugin contains

- **Connector** `plinio-geo` at `https://geo-api.plinio.app/mcp` with three tools: `get_account_status`, `read_article_draft` and `order_blog_article`.
- **Skill** `plinio-geo-articles`, which shows Claude how to turn a request into a clear topic, order the article, check on orders and read drafts.

## Use it

1. Install the plugin and connect the plinio GEO connector. You sign in on plinio's own sign-in page; Claude never sees your password.
2. Ask Claude, in German or English, for example:
   - "Schreib einen Blogartikel für meine Zahnarztpraxis zum Thema Wurzelbehandlung."
   - "Wie ist der Stand meines plinio-Kontos?"
   - "Show me my latest draft and tell me what you would improve."

You need a plinio account with a confirmed email address. You can create one at https://geo.plinio.app/registrieren; the first article is free. Articles and connector responses are in German.

## Data and privacy

- **Sent to plinio GEO** (geo-api.plinio.app, operated by Bureau Wehrmann, Kissing, Germany): only the topics you order and the IDs of the drafts you ask to read. The rest of your conversation is not sent.
- **Returned to Claude:** your account status (email confirmation, activation, articles left), your recent orders and drafts with their status and dashboard links, and the text of a draft you ask to read (long drafts are shortened, with a link to the full text).
- **Sign-in:** you connect through plinio's own sign-in page (OAuth). Claude only sees your own account, and you can disconnect at any time in Claude's connector settings.
- The plugin itself stores nothing and runs no code on your computer.

- Help: https://geo.getplinio.com/claude/
- Privacy policy: https://geo.getplinio.com/datenschutz.html#konnektor
- Legal notice: https://geo.getplinio.com/impressum.html
- Support: geo@getplinio.com
