---
name: airbox-templates
description: Writes to WhatsApp customers through Airbox inside and outside the 24-hour window. Answers with free text while the window is open, sends an approved template with its parameters when it is closed, records the customer's consent before writing first and recovers from outside_window. Use it when asked to message customers who have not written in a day, to send WhatsApp templates or reminders, or to fix outside_window, no_consent or template errors.
---

# Templates and the 24-hour window with Airbox

WhatsApp lets free text through only as a reply, within 24 hours of the customer's last message. To write after that, or to write first, send a template Meta approved. Instagram has no templates. Follow the steps in order. [Templates and consent](https://airboxhq.dev/docs/templates.md) is the whole guide. If the project has no Airbox SDK or key yet, follow the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md) first.

## Rules

- Work with a test key from `AIRBOX_API_KEY`. It starts with `abx_test_` and sends only to the simulator. Move to a live key only when the person asks.
- Record consent only for a customer who agreed to hear from the business, never just to get past `no_consent`.
- Change nothing in the person's Airbox account. Meta approves the templates, and the API lists and sends them.

## 1. Check the window

`free_text_until` says until when you may answer a customer with free text. It comes on each `message.received` event and on the contact from `GET /v1/contacts/{id}`, and a new message from the customer moves it. On the contact it is `null` when they have not written in the last 90 days.

- Before `free_text_until`: send free text, `POST /v1/messages` with `type` `text`. See [Sending messages](https://airboxhq.dev/docs/sending.md).
- After it, or `null` on WhatsApp: send a template.

## 2. Pick a template

`GET /v1/templates` lists the number's approved templates with their `name`, `language`, `category`, `parameters`, the placeholders in the order their values go, and `body`, the text with the placeholders in it. `airbox templates list` shows them in a terminal.

In test mode too the templates come from the workspace's WhatsApp number, so until one is connected the list is empty and a template send gets `template_not_found`.

## 3. Send it

`POST /v1/messages` with `type` `template`:

- `to` (string, required): The customer's number in E.164, for example `+77011234567`. Up to 32 characters.
- `channel` (string, required): `whatsapp`: templates exist only there.
- `type` (string, required): `template`.
- `template.name` (string, required): The template's name, as `GET /v1/templates` lists it. Up to 512 characters.
- `template.language` (string, required): The template's language code, as `GET /v1/templates` lists it. Up to 15 characters.
- `template.parameters` (array or object): The values for the template's placeholders in their order, or an object by name for named placeholders. Up to 100 strings of up to 1,024 characters.

Positional placeholders, such as `{{1}}`, take an array in their order, and named ones may take an object by name.

Send an `Idempotency-Key`, such as the order number, so a retry never sends twice. The calls in each SDK:

| Endpoint | Node.js | PHP | Python | Go | .NET | Rust |
| --- | --- | --- | --- | --- | --- | --- |
| `POST /v1/messages (template)` | `client.templates.send()` | `$client->templates->send()` | `client.templates.send()` | `client.Templates.Send()` | `client.Templates.SendAsync()` | `client.templates().send()` |
| `GET /v1/templates` | `client.templates.list()` | `$client->templates->list()` | `client.templates.list()` | `client.Templates.List()` | `client.Templates.ListAsync()` | `client.templates().list()` |
| `POST /v1/contacts/{phone}/consent` | `client.contacts.grantConsent()` | `$client->contacts->grantConsent()` | `client.contacts.grant_consent()` | `client.Contacts.GrantConsent()` | `client.Contacts.GrantConsentAsync()` | `client.contacts().grant_consent()` |
| `DELETE /v1/contacts/{phone}/consent` | `client.contacts.withdrawConsent()` | `$client->contacts->withdrawConsent()` | `client.contacts.withdraw_consent()` | `client.Contacts.WithdrawConsent()` | `client.Contacts.WithdrawConsentAsync()` | `client.contacts().withdraw_consent()` |

[Templates and consent](https://airboxhq.dev/docs/templates.md) has the code for each SDK. In a terminal: `airbox messages send --to +77011234567 --template order_ready --language en --param 1042`, with one `--param` for each placeholder.

## 4. Record consent

Before a template goes to a number that has never written to the workspace, record that the customer agreed: `POST /v1/contacts/{phone}/consent`, or `airbox contacts consent grant +77011234567`. When they change their mind, `DELETE /v1/contacts/{phone}/consent`, or `airbox contacts consent withdraw +77011234567`. Consent recorded with a test key counts only on the simulator.

## 5. Recover from errors

A refused send keeps its `Idempotency-Key`, so send the corrected message with a new one.

- `outside_window`: The customer has not written to you in the last 24 hours, and WhatsApp lets free text through only as a reply. Send an approved template.
- `template_not_found`: There is no approved template with this name and language. GET /v1/templates lists the approved ones.
- `template_parameters`: The values do not fit the template: it needs one value, not empty, for each placeholder.
- `template_unsupported`: Templates exist only on WhatsApp. On this channel send text, or send the template with channel whatsapp.
- `no_consent`: The customer has not agreed to hear from you. Once they agree, record it with POST /v1/contacts/{phone}/consent.
- `opted_out`: The customer asked not to be written to, so you may not write to them first.
- `messaging_limit`: The number has used up its daily WhatsApp limit: in the last 24 hours it has already written first to as many customers as Meta allows. Meta sets one limit for all the numbers of a business portfolio, from 250 to unlimited. You can write to new customers again once the first of those messages are 24 hours old, and you can answer anyone who wrote to you in the last 24 hours right now. Meta raises the limit on its own while message quality stays high.

## 6. Report

Tell the person where the code checks the window, which templates it sends and where consent is recorded. Name what is left to them: the templates Meta has to approve and a WhatsApp number connected to the workspace.
