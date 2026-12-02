---
name: plinio-geo-articles
description: Order, track and review blog posts, guides and expert articles (Blogartikel, Ratgeber, Fachbeiträge) for the user's own business website with plinio GEO. Use when the user wants a blog or expert article, or SEO and GEO content, for their own practice, law firm, tax firm or local business website, asks which blog topics would help customers find their website in Google or AI assistants, or wants to check or read their plinio drafts. Not for academic essays, other people's websites, or when the user asks Claude to write a text directly in the chat.
---

# Articles for the user's website with plinio GEO

plinio GEO writes articles for the user's own business website, following the guidelines stored in their account and their local context. Every article is reviewed editorially, and finished drafts wait in the plinio dashboard, where the user reviews, edits and approves them. Nothing is published without that approval.

The tools come from the plinio GEO connector:

- `get_account_status`: account state (`konto`), the user's orders (`eigene_aufträge`) and the latest drafts (`neueste_entwürfe`), each draft with its `entwurf_id` and a dashboard `link`.
- `read_article_draft`: the full text of one finished draft. Pass the draft's `entwurf_id` as `draft_id`.
- `order_blog_article`: orders an article on a `topic`.

If these tools aren't available in the conversation, the connector isn't connected yet. Say briefly that the user can connect the plinio GEO connector (accounts at https://geo.plinio.app/registrieren), and offer to help directly in the chat instead.

The connector answers in German, and plinio writes the articles in German. Reply in the user's language. Phrase the `topic` in German, and if the user wrote in another language, mention that the article will be in German.

## Ordering an article

1. If you don't know the account state yet, call `get_account_status` first and check `konto`:
   - `e_mail_bestätigt` is false: the user has to confirm their email address first, using the link in their registration email. Don't order yet.
   - `freie_beiträge` is 0: pass on `konto.hinweis`. For a free account it means more articles require activating the account; for an active account a new order is scheduled for next month. Tell the user before ordering.
2. Turn the request into one clear topic of 3 to 160 characters on a single line, ideally as the question a customer would ask, for example "Wie lange dauert eine Wurzelbehandlung?" or "Was kostet eine Erstberatung im Arbeitsrecht in Augsburg?". Keep the user's wording where it is already specific. If the request is vague, suggest two or three concrete topics and let the user choose.
3. If you reworded the topic noticeably or chose it yourself, confirm it with the user before ordering. If the user named the topic and asked to order it, order it.
4. Call `order_blog_article` with the `topic`. For several topics, check `freie_beiträge` first, tell the user how many can be written now and how many would be scheduled for next month, and order them one at a time after the user agrees.
5. Tell the user what happened, in plain words:
   - `vorhanden` is true: the same topic was ordered recently. Pass on the `hinweis` with the earlier order instead of reporting a new order.
   - `status` "angenommen": the draft is written in the background and is usually ready within a few minutes.
   - `status` "eingeplant": this month's articles are used up; the article is planned for `eingeplant_fuer`.
   - An error result: pass on the connector's message, including any link in it. If the topic was rejected as unreadable, remove unusual characters or line breaks and try once more, or ask the user to rephrase.
6. Once an order is accepted, don't also write a full article of your own on the same topic, since the user asked plinio to write it with their stored guidelines. If the order couldn't be placed, or the user asks for a draft or outline from you, help directly.

## Checking on orders and reading drafts

- For "what happened to my article" or "what is waiting for me", call `get_account_status` and summarize briefly: topic, status and, for finished drafts, the dashboard `link`. Scheduled orders show as waiting. Drafts in `neueste_entwürfe` with `herkunft` "Monatsplanung" come from the account's monthly plan, not from an order in the chat.
- Only finished drafts can be read. To read one, call `read_article_draft` with its `entwurf_id` as `draft_id`. Show the text as returned. If the text was shortened, say so and give the dashboard link.
- When the user asks for feedback on a draft, review it like an editor: accuracy, clarity, whether it answers the question in the title, and whether numbers and calculations add up. Suggest concrete changes. Changes and approval happen in the plinio dashboard; give the link. For medical, legal or tax content, remind the user to check the facts before approving.

## Choosing topics

When the user asks what to write about, suggest topics their customers actually ask about: concrete questions about costs, duration, procedure, eligibility, risks or local availability, rather than broad themes everyone already covers. Ask about the business and region if you don't know them. Order only the topics the user confirms.
