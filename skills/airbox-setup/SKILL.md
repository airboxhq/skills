---
name: airbox-setup
description: Adds Airbox to this project so it sends and receives WhatsApp and Instagram messages through Meta's official API. Installs the SDK, reads the key from AIRBOX_API_KEY, tries a message on the simulator and adds a webhook route that checks signatures and receives customers' messages. Use it when asked to connect WhatsApp or Instagram, or to set up Airbox. To write to customers who have not written in a day use airbox-templates, and for delivery statuses and every other webhook event use airbox-webhooks.
---

# Set up Airbox

Airbox is one REST API for WhatsApp and Instagram messages. Read the gotchas, then follow the steps in order. [llms.txt](https://airboxhq.dev/llms.txt) indexes the docs, and [llms-full.txt](https://airboxhq.dev/llms-full.txt) holds the whole API in one file.

Airbox's MCP server, https://mcp.airboxhq.dev/mcp, searches these docs and sends on the simulator from your own tools, once the person approves it in the browser. [MCP server](https://airboxhq.dev/docs/mcp.md) has the line for each agent.

## Gotchas

- A test key starts with `abx_test_` and sends only to the simulator. A `sent` status with it means no phone got anything.
- `202` with status `queued` is a success: the message goes on its own. Send it again only with the same `Idempotency-Key`, or the customer gets it twice.
- Numbers go in E.164, such as `+77011234567`. Turn the numbers the project stores, such as `8 701 123 45 67`, into E.164 before sending.
- To write first on WhatsApp, or a day after the customer last wrote, send a template with the SDK's `templates.send()`, as airbox-templates shows.
- The webhook signature is checked on the body exactly as it arrived. Parsing the JSON or trimming its strings first breaks the check.
- Webhooks can't reach localhost.
- You can't connect the client's WhatsApp number. Its owner joins it by a link. See [Connecting a client](https://airboxhq.dev/docs/connecting.md).

## Guardrails

- Keep the key and the signing secret on the server, in environment variables. Never write them in code, print them or commit them, and check that `.env` is in `.gitignore`.
- Stop and ask the person before you add the MCP server, use a live key or send to a real number.
- If the person pastes a live key, one starting with `abx_live_`, put it in no file and repeat it in no message. Ask for a test key instead: a live key waits until they ask to go live.
- Change nothing in the person's Airbox account: revoke no key and delete nothing.

## 1. Get the key

Read `AIRBOX_API_KEY` from the environment. If it is not set and the MCP server is connected, call `new_test_key` and give the person its link: they make the key and add its line to `.env` themselves. Otherwise ask them to sign up at https://app.airboxhq.dev/signup, confirm their email and paste the test key shown then, and save it in the project's `.env` as `AIRBOX_API_KEY`.

## 2. Install the SDK

Install the SDK for the project's language:

- Node.js: `npm install @airboxhq/api`
- PHP: `composer require airboxhq/airbox-php`
- Laravel: `composer require airboxhq/airbox-laravel`
- Python: `pip install airboxhq`
- Go: `go get github.com/airboxhq/airbox-go`
- .NET: `dotnet add package AirboxHQ`
- Rust: `cargo add airboxhq`

With no SDK for the language, call `https://api.airboxhq.dev/v1` with `Authorization: Bearer <key>`. [SDKs](https://airboxhq.dev/docs/sdks.md) has a runnable example project for each language.

## 3. Try it on the simulator

1. Write as a made-up customer with `POST /v1/test/inbound`. See [Test mode](https://airboxhq.dev/docs/test-mode.md).
2. Answer that number with free text, `POST /v1/messages` with `type` `text`. The code for each SDK is in [Quickstart](https://airboxhq.dev/docs/quickstart.md), step 3.
3. Check the answer: `201` with status `sent`, or `202` with `queued`.

## 4. Receive messages

Add a public route for Airbox's webhooks. It checks the signature with the SDK and `AIRBOX_WEBHOOK_SECRET`, answers 200 at once, skips a `webhook-id` it has handled, as a retry repeats it, and handles the event after. Each customer message comes as `message.received`. The receiver for each SDK is in [Quickstart](https://airboxhq.dev/docs/quickstart.md), step 4. For delivery statuses and the other events, follow airbox-webhooks or [Webhooks](https://airboxhq.dev/docs/webhooks.md).

Ask the person to deploy the project or open a tunnel to it, paste the route's address on the Webhook page of their Airbox account, tick `message.received` and save the Signing secret as `AIRBOX_WEBHOOK_SECRET`. Then write as a customer again: `message.received` should reach the route.

## 5. Report

Tell the person what you installed, where the key and the secret are read, and the webhook route's address. Name what is left to them: the webhook address and its secret, a live key when they are ready, and their client's number, which joins by a link.
