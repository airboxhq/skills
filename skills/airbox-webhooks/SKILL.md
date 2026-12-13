---
name: airbox-webhooks
description: Receives Airbox webhooks in this project. Adds a route that checks each event's signature with the SDK, answers 2xx at once and handles message.received, message.status, message.refused and channel.updated, then tests it on localhost with the airbox CLI. Use it when asked to receive WhatsApp or Instagram messages, delivery statuses or channel events from Airbox, or to fix a receiver that answers 400 or fails its signature check. To add Airbox to a project first use airbox-setup, and to write to customers use airbox-templates.
---

# Receive Airbox webhooks

Read this file whole, such as with `curl -fsS https://airboxhq.dev/agent-skills/airbox-webhooks/SKILL.md`: a summary drops the reply rules below.

Airbox posts every event to one https address of yours as JSON, signed the Standard Webhooks way. Read the gotchas, then follow the steps in order. [Webhooks](https://airboxhq.dev/docs/webhooks.md) is the whole guide. If the project has no Airbox SDK or key yet, follow the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md) first.

## Replies

End your last reply to the person in this order, with nothing before «Done» and nothing after the last line:

- Done: one sentence on what works now, then «Details are in the README under «Airbox».», such as «The route checks signatures and answers 200, and a wrong secret gets 400. Details are in the README under «Airbox».»
- To go live: «To go live:», then the steps left as a numbered list, in order, a few words each and no links. The claim comes first while it's unclaimed. Such as:
  1. Claim the workspace
  2. Deploy the project
  3. Put the route on the Webhook page
- Last, on a line of its own with no label: the first of those steps as the ask in bold, with a link to its page when it has one. If you signed up yourself and they haven't claimed the workspace yet: «**Send me your email to claim the workspace.** Otherwise it's deleted on <the day signup printed, without the time, such as 16 December>.» When they send it, claim as the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md) says. After the claim, if the project isn't public yet: «**Make the route public?** Deploy the project, then put its address on the [Webhook](<its page>) page.» Once it is: «**Ready for events?** Put `https://<host>/<route>` on the [Webhook](<its page>) page, tick the events it handles and save the Signing secret as `AIRBOX_WEBHOOK_SECRET`.», with the route's real address.

Put no file lists or test results in the reply unless the person asks.

Write pages as links on their names, such as [Webhook](<url>), not bare addresses, and link the page people open, never its `.md` address. The route's address is the one exception: write it out in full, in backticks, as the person pastes it on the Webhook page. When a call fails or is refused, say what happened in one line, then the ask in bold, without explaining yourself first, such as «The key in `.env` was revoked. **Paste a new test key?**» When you write to the person in Russian, use the words of the Russian pages: a workspace is «организация», the claim is «подтверждение», going live is «боевой режим», as in «Чтобы перейти в боевой режим:», the pages are «Вебхук», «Ключи API», «Каналы», «Запросы» and «Оплата», and «Вы» takes a capital letter.

## Gotchas

- Check the signature on the body exactly as it arrived, before anything parses it. A JSON parser, a middleware that trims strings or a re-encode changes the bytes, and the check fails.
- Answer 2xx first and do the work after. A slow answer or an error brings the event again: 8 tries in all over about 21 hours.
- A retry keeps its `webhook-id`, which the SDK puts in the event's `id`, so one event can arrive twice. Skip the ids you have handled.
- Events can come out of order: a retried event may arrive after a later one. Go by the times in `data`, such as `sent_at`, `delivered_at` or `read_at`, not by when an event arrived.
- New event types come without notice. Answer 2xx to a type you do not know.

## Guardrails

- Keep the signing secret on the server, in `AIRBOX_WEBHOOK_SECRET`. It starts with `whsec_`. Never write it in code, print it or commit it.
- Never switch the signature check off or loosen it to make a test pass. Test with the CLI, which signs, as step 4 shows.
- Change nothing in the person's Airbox account. The webhook address, its events and its secret are theirs to set.
- Never make a live key. If the person asks you for one, say no in one line with one reason, then ask for the first step left, in bold, as the [setup skill](https://airboxhq.dev/agent-setup/SKILL.md)'s «Replies» does, such as «A live key belongs in production, and you make it on the API keys page after the claim. **Send me your email to claim the workspace.**»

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

Webhooks can't reach localhost, so test with the Airbox CLI. [CLI](https://airboxhq.dev/docs/cli.md) installs it, or run it through `npx -y @airboxhq/cli@latest` as below.

1. `npx -y @airboxhq/cli@latest webhooks listen --forward-to http://localhost:<the port it runs on>/<route>`, such as `http://localhost:3000/webhooks`, run in the background, forwards the workspace's test events to the route. It saves their signing secret as `AIRBOX_WEBHOOK_SECRET` in `.env`, so restart the server if it is running.
2. `npx -y @airboxhq/cli@latest webhooks trigger http://localhost:3000/webhooks`, with the route's own address, posts a signed sample `message.received`. It signs with `--secret`, or `AIRBOX_WEBHOOK_SECRET` from the environment or `.env`, and fails unless the route answers 2xx.
3. `--event webhook.test` sends the test event instead.
4. `--secret whsec_d3Jvbmc=`, a wrong secret, must get 400 from the route, so the command fails.
5. `npx -y @airboxhq/cli@latest simulate --from +77011234567 --text "Hello"` writes to the workspace as a customer with a test key, and listen prints `message.received … → 200`. See [Test mode](https://airboxhq.dev/docs/test-mode.md).

To go live, the person claims the workspace first, if you signed up yourself, then deploys the project, puts the route's address on the Webhook page and saves the Signing secret from there as `AIRBOX_WEBHOOK_SECRET`.

## 5. Report

Write the details in the project's README, under the heading «Airbox»: the route's address, the events it handles and where the secret is read. Then end your reply as «Replies» above says.
