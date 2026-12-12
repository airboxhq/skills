---
name: airbox-webhooks
description: Receives Airbox webhooks in this project. Adds a route that checks each event's signature with the SDK, answers 2xx at once and handles message.received, message.status, message.refused and channel.updated, then tests it on localhost with the airbox CLI. Use it when asked to receive WhatsApp or Instagram messages, delivery statuses or channel events from Airbox, or to fix a receiver that answers 400 or fails its signature check. To add Airbox to a project first use airbox-setup, and to write to customers use airbox-templates.
---

# Receive Airbox webhooks

Airbox posts every event to one https address of yours as JSON, signed the Standard Webhooks way. Read the gotchas, then follow the steps in order. [Webhooks](https://airboxhq.dev/docs/webhooks.md) is the whole guide. If the project has no Airbox SDK or key yet, follow the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md) first.

## Gotchas

- Check the signature on the body exactly as it arrived, before anything parses it. A JSON parser, a middleware that trims strings or a re-encode changes the bytes, and the check fails.
- Answer 2xx first and do the work after. A slow answer or an error brings the event again: 8 tries in all over about 21 hours.
- A retry keeps its `webhook-id`, so one event can arrive twice. Skip the ids you have handled.
- Events can come out of order: a retried event may arrive after a later one. Go by the times in `data`, such as `sent_at`, `delivered_at` or `read_at`, not by when an event arrived.
- New event types come without notice. Answer 2xx to a type you do not know.

## Guardrails

- Keep the signing secret on the server, in `AIRBOX_WEBHOOK_SECRET`. It starts with `whsec_`. Never write it in code, print it or commit it.
- Never switch the signature check off or loosen it to make a test pass. Test with the CLI, which signs, as step 4 shows.
- Change nothing in the person's Airbox account. The webhook address, its events and its secret are theirs to set.

## 1. Add the route

Add a public `POST` route. Pass the raw body and the headers to the SDK's call, which checks `webhook-id`, `webhook-timestamp` and `webhook-signature` with the secret in `AIRBOX_WEBHOOK_SECRET`:

- Node.js: `verifyWebhook` from `@airboxhq/api`
- PHP: `Airbox\Webhook::verify` from `airboxhq/airbox-php`
- Python: `verify_webhook` from `airboxhq`
- Go: `airbox.VerifyWebhook` from `github.com/airboxhq/airbox-go`
- .NET: `Airbox.Webhooks.Verify` from `AirboxHQ`
- Rust: `airboxhq::webhooks::verify` from `airboxhq`

Answer 400 when the call refuses the event, and 500 when the secret is missing. In PHP the call returns an object, so read `$event->type` and `$event->data`. In Laravel pass the secret from `config()` as the third argument, such as `Webhook::verify($request->getContent(), $request->headers->all(), config('airbox.webhook.secret'))`, since the SDK's own reading of the environment, like `env()`, finds nothing once the config is cached. [Webhooks](https://airboxhq.dev/docs/webhooks.md) has a whole receiver for each SDK, and how to check the signature by hand without one.

With Laravel, `airboxhq/airbox-laravel` checks the signature on its own route, `POST /airbox/webhook`, and fires `MessageReceived`, `MessageStatusUpdated`, `MessageRefused` or `ChannelUpdated` by the event's type. Listen to those instead of adding a route.

## 2. Answer at once

Answer 2xx as soon as the signature checks out, and handle the event after, in a queued job where the project has queues. Skip an event whose `webhook-id` you have handled, as a retry repeats it.

## 3. Handle each event

Each event has `type`, `timestamp`, `workspace` and `data`. Act on `type`:

- `message.received`: a customer wrote. `data` has `from`, `channel`, `contact_id`, `type` with the text or the file, and `free_text_until`, until when you may answer with free text. See [message.received](https://airboxhq.dev/docs/api/message-received.md).
- `message.status`: a message was `sent`, `delivered`, `read` or `failed`, the reason in `error.code`. `data` is the whole message, and `sent_by` says who sent it. See [message.status](https://airboxhq.dev/docs/api/message-status.md).
- `message.refused`: a message will not go, the reason in `error`. See [message.refused](https://airboxhq.dev/docs/api/message-refused.md).
- `channel.updated`: a channel was connected or cut off, an alert came or went, or its health, quality or limit changed. `data` is the whole channel. See [channel.updated](https://airboxhq.dev/docs/api/channel-updated.md).
- `webhook.test`: a test from the Webhook deliveries page. Answer 2xx and ignore it.

With several workspaces, tell their events apart by `workspace.id`.

## 4. Test it on localhost

Webhooks can't reach localhost, so test with the Airbox CLI. [CLI](https://airboxhq.dev/docs/cli.md) installs it.

1. `airbox webhooks trigger http://localhost:3000/webhooks`, with the route's own address, posts a signed sample `message.received`. It signs with `AIRBOX_WEBHOOK_SECRET` or `--secret`, and fails unless the route answers 2xx.
2. `--event webhook.test` sends the test event instead.
3. `--secret whsec_d3Jvbmc=`, a wrong secret, must get 400 from the route, so the command fails.

Once the route is public and on the Webhook page, `airbox simulate --from +77011234567 --text "Hello"` writes to the workspace as a customer with a test key, and `message.received` reaches the route. See [Test mode](https://airboxhq.dev/docs/test-mode.md).

## 5. Report

Tell the person the route's address and where the secret is read. Name what is left to them: deploy the project or open a tunnel to it, paste the route's address on the Webhook page of their Airbox account, tick the events it handles and put the Signing secret in `.env` as `AIRBOX_WEBHOOK_SECRET`.
