---
name: airbox-templates
description: Writes to WhatsApp customers through Airbox inside and outside the 24-hour window. Answers with free text while the window is open, sends an approved template with its parameters when it is closed, records the customer's consent before writing first and recovers from outside_window. Use it when asked to message customers who have not written in a day, to send WhatsApp templates or reminders, to send to a list of customers, or to fix outside_window, no_consent or template errors. To add Airbox to a project first use airbox-setup, and to receive events use airbox-webhooks.
---

# Templates and the 24-hour window with Airbox

Read this file whole, such as with `curl -fsS https://airboxhq.dev/agent-skills/airbox-templates/SKILL.md`: a summary drops the reply rules below.

WhatsApp lets free text through only as a reply, within 24 hours of the customer's last message. To write after that, or to write first, send a template Meta approved. Read the gotchas, then follow the steps in order. [Templates and consent](https://airboxhq.dev/docs/templates.md) is the whole guide. If the project has no Airbox SDK or key yet, follow the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md) first.

## Replies

End your last reply to the person in this order, with nothing before «Done» and nothing after the last line:

- Done: one sentence on what works now, then «Details are in the README under «Airbox».», such as «It answers with text within the 24 hours, sends order_ready after them and records consent first. Details are in the README under «Airbox».»
- To go live: «To go live:», then the steps left as a numbered list, in order, a few words each and no links. Take them from `npx -y @airboxhq/cli@latest workspaces current`, which puts the claim first while it's unclaimed, and add the templates Meta hasn't approved. Such as:
  1. Claim the workspace
  2. Connect your client's number
  3. Get order_ready approved
  4. Pay for the number
  5. Make a live key
- Last, on a line of its own with no label: the first of those steps as the ask in bold, with a link to its page when it has one. If you signed up yourself and they haven't claimed the workspace yet: «**Send me your email to claim the workspace.** Otherwise it's deleted on <the day signup printed, without the time, such as 16 December>.» When they send it, claim as the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md) says. After the claim, with no WhatsApp number in the workspace: «**Connect your client's number?** Send them the link from the [Channels](<its page>) page.» Otherwise, for a template the code sends that Meta hasn't approved: «**Get order_ready approved?** Have your client make it in WhatsApp Manager and send it to Meta for review.»

Put no file lists or test results in the reply unless the person asks.

Write pages as links on their names, such as [Channels](<url>), not bare addresses, and link the page people open, never its `.md` address. For several clients, write one line per client with its pages as named links, and say the steps they share once. When a call fails or is refused, say what happened in one line, then the ask in bold, without explaining yourself first, such as «The key in `.env` was revoked. **Paste a new test key?**» When you write to the person in Russian, use the words of the Russian pages: a workspace is «организация», the claim is «подтверждение», going live is «боевой режим», as in «Чтобы перейти в боевой режим:», the pages are «Вебхук», «Ключи API», «Каналы», «Запросы» and «Оплата», and «Вы» takes a capital letter.

## Gotchas

- Only the customer's message opens the window or moves it. The business's own messages never do, so a chat the business keeps writing in still closes 24 hours after the customer last wrote.
- Meta bills the business for most templates, per message delivered, and a sent message can't be taken back.
- Numbers go in E.164, such as `+77011234567`. Turn the numbers the project stores, such as `8 701 123 45 67`, into E.164 before sending.
- A refused send keeps its `Idempotency-Key`. Send the corrected message with a new one.
- In test mode the templates still come from the workspace's WhatsApp number. Until one is connected the list is empty, and `template_not_found` is what a send gets.
- Instagram has no templates. Outside the window there, wait for the customer to write.

## Guardrails

- Work with a test key from `AIRBOX_API_KEY`. It starts with `abx_test_` and sends only to the simulator. Move to a live key only when the person asks.
- Stop and ask the person before a template or any message goes out with a live key. Show them the template, its values and who gets it, and ask again before writing to more than one customer at once.
- Record consent only for a customer who agreed to hear from the business, never just to get past `no_consent`.
- If no approved template says what the person wants, tell them. Never send one that says something else, or leave part of the message out to make it fit.
- Change nothing in the person's Airbox account. Meta approves the templates, and the API lists and sends them.
- Never make a live key. If the person asks you for one, say no in one line with one reason, then ask for the first step left, in bold, as the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md)'s «Replies» does, such as «A live key belongs in production, and you make it on the API keys page after the claim. **Send me your email to claim the workspace.**»

## 1. Check the window

`free_text_until` says until when you may answer a customer with free text. It comes on each `message.received` event and on the contact, and a new message from the customer moves it. On the contact it is `null` when they have not written in the last 90 days. Read it for each customer, even when writing to many. By phone, `GET /v1/contacts?phone=+77011234567`: `client.contacts.list({ phone })` in Node.js and `$client->contacts->list(['phone' => $phone])` in PHP. An empty list means they have never written. By id, `GET /v1/contacts/{id}`.

- Before `free_text_until`: send free text, `POST /v1/messages` with `type` `text`. See [Sending messages](https://airboxhq.dev/docs/sending.md).
- After it, `null` or no contact, on WhatsApp: send a template.

## 2. Pick a template

`GET /v1/templates` lists the number's approved templates with their `name`, `language`, `category`, `parameters`, the placeholders in the order their values go, and `body`, the text with the placeholders in it. `airbox templates list` shows them in a terminal.

## 3. Send it

`POST /v1/messages` with `type` `template`:

- `to` (string, required): The customer's number in E.164, for example `+77011234567`. Up to 32 characters.
- `channel` (string, required): `whatsapp`: templates exist only there.
- `type` (string, required): `template`.
- `template.name` (string, required): The template's name, as `GET /v1/templates` lists it. Up to 512 characters.
- `template.language` (string, required): The template's language code, as `GET /v1/templates` lists it. Up to 15 characters.
- `template.parameters` (array or object): The values for the template's placeholders in their order, or an object by name for named placeholders. Up to 100 strings of up to 1,024 characters.

Positional placeholders, such as `{{1}}`, take an array in their order, and named ones may take an object by name.

Send an `Idempotency-Key`, such as the order number, so a retry never sends twice. In Node.js, PHP and Laravel:

```javascript
const { data, error } = await client.templates.send("order_ready", { to: "+77011234567", language: "en", parameters: ["1042"] }, { idempotencyKey: "order-1042" });
```

```php
$client->templates->send('order_ready', ['to' => '+77011234567', 'language' => 'en', 'parameters' => ['1042']], ['idempotency_key' => 'order-1042']);
Airbox::templates()->send('order_ready', ['to' => '+77011234567', 'language' => 'en', 'parameters' => ['1042']], ['idempotency_key' => 'order-1042']);
```

The calls in each SDK:

| Endpoint | Node.js | PHP | Python | Go | .NET | Rust |
| --- | --- | --- | --- | --- | --- | --- |
| `POST /v1/messages (template)` | `client.templates.send()` | `$client->templates->send()` | `client.templates.send()` | `client.Templates.Send()` | `client.Templates.SendAsync()` | `client.templates().send()` |
| `GET /v1/templates` | `client.templates.list()` | `$client->templates->list()` | `client.templates.list()` | `client.Templates.List()` | `client.Templates.ListAsync()` | `client.templates().list()` |
| `POST /v1/contacts/{phone}/consent` | `client.contacts.grantConsent()` | `$client->contacts->grantConsent()` | `client.contacts.grant_consent()` | `client.Contacts.GrantConsent()` | `client.Contacts.GrantConsentAsync()` | `client.contacts().grant_consent()` |
| `DELETE /v1/contacts/{phone}/consent` | `client.contacts.withdrawConsent()` | `$client->contacts->withdrawConsent()` | `client.contacts.withdraw_consent()` | `client.Contacts.WithdrawConsent()` | `client.Contacts.WithdrawConsentAsync()` | `client.contacts().withdraw_consent()` |

[Templates and consent](https://airboxhq.dev/docs/templates.md) has the code for each SDK, and each SDK's page its other calls: [Node.js](https://airboxhq.dev/docs/sdks/node.md), [PHP](https://airboxhq.dev/docs/sdks/php.md), [Laravel](https://airboxhq.dev/docs/sdks/laravel.md), [Python](https://airboxhq.dev/docs/sdks/python.md), [Go](https://airboxhq.dev/docs/sdks/go.md), [.NET](https://airboxhq.dev/docs/sdks/dotnet.md), [Rust](https://airboxhq.dev/docs/sdks/rust.md). In a terminal: `airbox messages send --to +77011234567 --template order_ready --language en --param 1042`, with one `--param` for each placeholder.

## 4. Record consent

Before a template goes to a number that has never written to the workspace, record that the customer agreed: `POST /v1/contacts/{phone}/consent`, or `airbox contacts consent grant +77011234567`. When they change their mind, `DELETE /v1/contacts/{phone}/consent`, or `airbox contacts consent withdraw +77011234567`. Consent recorded with a test key counts only on the simulator.

## 5. Recover from errors

- `outside_window`: The customer has not written to you in the last 24 hours, and WhatsApp lets free text through only as a reply. Send an approved template.
- `template_not_found`: There is no approved template with this name and language. GET /v1/templates lists the approved ones.
- `template_parameters`: The values do not fit the template: it needs one value, not empty, for each placeholder.
- `template_unsupported`: Templates exist only on WhatsApp. On this channel send text, or send the template with channel whatsapp.
- `no_consent`: The customer has not agreed to hear from you. Once they agree, record it with POST /v1/contacts/{phone}/consent.
- `opted_out`: The customer asked not to be written to, so you may not write to them first.
- `messaging_limit`: The number has used up its daily WhatsApp limit: in the last 24 hours it has already written first to as many customers as Meta allows. Meta sets one limit for all the numbers of a business portfolio, from 250 to unlimited. You can write to new customers again once the first of those messages are 24 hours old, and you can answer anyone who wrote to you in the last 24 hours right now. Meta raises the limit on its own while message quality stays high.

## 6. Report

Write the details in the project's README, under the heading «Airbox»: where the code checks the window, which templates it sends and where consent is recorded. Then end your reply as «Replies» above says.
