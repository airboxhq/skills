---
name: airbox-webhooks
description: Receives Airbox webhooks in this project. Adds a route that checks each event's signature with the SDK, answers 2xx at once and handles message.received, message.status, message.refused and channel.updated, then tests it on localhost with a signed sample. Use it when asked to receive WhatsApp or Instagram messages, delivery statuses or channel events from Airbox, or to fix a receiver that answers 400 or fails its signature check. To add Airbox to a project first use airbox-setup, and to write to customers use airbox-templates.
---

# Receive Airbox webhooks

Airbox posts every event to one https address of yours as JSON, signed the Standard Webhooks way. Read the gotchas, then follow the steps in order. [Webhooks](https://airboxhq.dev/docs/webhooks.md) is the whole guide. If the project has no Airbox SDK or key yet, follow the `airbox-setup` skill first.

## Replies

End your last reply to the person in this order, with nothing before «Done» and nothing after the last line:

- Done: one sentence on what works now, then «Details are in the README under «Airbox».», such as «The route checks signatures and answers 200, and a wrong secret gets 400. Details are in the README under «Airbox».»
- To go live: «To go live:», then the steps left as a numbered list, in order, a few words each and no links. Such as:
  1. Deploy the project
  2. Put the route on the Webhook page
- Last, on a line of its own with no label: the first of those steps as the ask in bold, with a link to its page when it has one. If the project isn't public yet: «**Make the route public?** Deploy the project, then put its address on the [Webhook](<its page>) page.» Once it is: «**Ready for events?** Put `https://<host>/<route>` on the [Webhook](<its page>) page, tick the events it handles and save the Signing secret as `AIRBOX_WEBHOOK_SECRET`.», with the route's real address.

Put no file lists or test results in the reply unless the person asks.

Write pages as links on their names, such as [Webhook](<url>), not bare addresses, and link the page people open, never its `.md` address. The route's address is the one exception: write it out in full, in backticks, as the person pastes it on the Webhook page. When a call fails or is refused, say what happened in one line, then the ask in bold, without explaining yourself first, such as «The key in `.env` was revoked. **Paste a new test key?**» When you write to the person in Russian, use the words of the Russian pages: a workspace is «организация», going live is «боевой режим», as in «Чтобы перейти в боевой режим:», the pages are «Вебхук», «Ключи API», «Каналы», «Запросы» and «Оплата», and «Вы» takes a capital letter.

## Gotchas

- Check the signature on the body exactly as it arrived, before anything parses it. A JSON parser, a middleware that trims strings or a re-encode changes the bytes, and the check fails.
- Answer 2xx first and do the work after. A slow answer or an error brings the event again: 8 tries in all over about 21 hours.
- A retry keeps its `webhook-id`, which the SDK puts in the event's `id`, so one event can arrive twice. Skip the ids you have handled.
- Events can come out of order: a retried event may arrive after a later one. Go by the times in `data`, such as `sent_at`, `delivered_at` or `read_at`, not by when an event arrived.
- New event types come without notice. Answer 2xx to a type you do not know.

## Guardrails

- Keep the signing secret on the server, in `AIRBOX_WEBHOOK_SECRET`. It starts with `whsec_`. Never write it in code, print it or commit it.
- Never switch the signature check off or loosen it to make a test pass. Test with a signed sample, as step 4 shows.
- Change nothing in the person's Airbox account. The webhook address, its events and its secret are theirs to set.
- Never make a live key. If the person asks you for one, say no in one line with one reason, then ask for the first step left, in bold, as the `airbox-setup` skill's «Replies» does, such as «A live key belongs in production, and you make it on the API keys page. **Set your webhook?**»

## 1. Add the route

Add a public `POST` route. Pass the raw body and the headers to the SDK's call, which checks `webhook-id`, `webhook-timestamp` and `webhook-signature` with the secret in `AIRBOX_WEBHOOK_SECRET`:

- Node.js: `verifyWebhook` from `@airboxhq/api`
- PHP: `Airbox\Webhook::verify` from `airboxhq/airbox-php`
- Python: `verify_webhook` from `airboxhq`
- Go: `airbox.VerifyWebhook` from `github.com/airboxhq/airbox-go`
- .NET: `Airbox.Webhooks.Verify` from `AirboxHQ`
- Rust: `airboxhq::webhooks::verify` from `airboxhq`

Answer 400 when the call refuses the event, and 500 when the secret is missing. In PHP the call returns an object, so read `$event->type` and `$event->data`. In Laravel pass the secret from `config()` as the third argument, such as `Webhook::verify($request->getContent(), $request->headers->all(), config('airbox.webhook.secret'))`, since the SDK's own reading of the environment, like `env()`, finds nothing once the config is cached. [Webhooks](https://airboxhq.dev/docs/webhooks.md) has a whole receiver for each SDK, and how to check the signature by hand without one.

With Laravel, `airboxhq/airbox-laravel` checks the signature on its own route, `POST /airbox/webhook`, and fires `MessageReceived`, `MessageStatusUpdated`, `MessageRefused` or `ChannelUpdated` by the event's type. Listen to those instead of adding a route. The route answers 200 once the listeners that aren't queued have run and skips no repeats, so queue slow work and skip an `$event->id` you have handled.

## 2. Answer at once

Answer 2xx as soon as the signature checks out, and handle the event after, in a queued job where the project has queues. Skip an event whose `id` you have handled, as a retry repeats it.

## 3. Handle each event

Each event has `id`, `type`, `mode`, `timestamp`, `workspace` and `data`. Act on `type`:

- `message.received`: a customer wrote. `data` has `from`, `channel`, `contact_id`, `type` with the text or the file, and `free_text_until`, until when you may answer with free text. See [message.received](https://airboxhq.dev/docs/api/message-received.md).
- `message.status`: a message was `sent`, `delivered`, `read` or `failed`, the reason in `error.code`. `data` is the whole message, and `sent_by` says who sent it. See [message.status](https://airboxhq.dev/docs/api/message-status.md).
- `message.refused`: a message will not go, the reason in `error`. See [message.refused](https://airboxhq.dev/docs/api/message-refused.md).
- `channel.updated`: a channel was connected or cut off, an alert came or went, or its health, quality or limit changed. `data` is the whole channel. See [channel.updated](https://airboxhq.dev/docs/api/channel-updated.md).
- `webhook.test`: a test from the Webhook deliveries page. Answer 2xx and ignore it.

With several workspaces, tell their events apart by `workspace.id`.

## 4. Test it on localhost

Webhooks can't reach localhost, so post signed samples to the route yourself. Run the project with `AIRBOX_WEBHOOK_SECRET` set to a throwaway secret, `whsec_` followed by base64 of 32 random bytes, without replacing a real one in `.env`.

1. Write a short script that signs a sample `message.received` body, shaped as [message.received](https://airboxhq.dev/docs/api/message-received.md) shows, and posts it to the local route. `webhook-id` is any new id, `webhook-timestamp` is the time in seconds, and `webhook-signature` is `v1,` followed by the base64 HMAC-SHA256 of `id.timestamp.body` under the bytes the secret holds after `whsec_`. The route must answer 2xx.
2. Send a `webhook.test` body the same way: 2xx.
3. Sign with a wrong secret: the route must answer 400.
4. Once the person has set the route's public address on the Webhook page (`webhook_link` gives its link) and saved the Signing secret as `AIRBOX_WEBHOOK_SECRET`, write as a customer with `simulate_inbound`. `list_deliveries` shows how the address answered, and `sign_delivery` gives an event's headers and body to post to the local route.

## 5. Report

Write the details in the project's README, under the heading «Airbox»: the route's address, the events it handles and where the secret is read. Then end your reply as «Replies» above says.
