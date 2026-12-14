---
name: airbox-setup
description: Adds Airbox to this project so it sends and receives WhatsApp and Instagram messages through Meta's official API. Adds the SDK, reads the key from AIRBOX_API_KEY, tries a message on the simulator and adds a webhook route that checks signatures and receives customers' messages. Use it when asked to connect WhatsApp or Instagram, or to set up Airbox. To write to customers who have not written in a day use airbox-templates, and for delivery statuses and every other webhook event use airbox-webhooks.
---

# Set up Airbox

Airbox is one REST API for WhatsApp and Instagram messages. Read the gotchas, then follow the steps in order. [llms.txt](https://airboxhq.dev/llms.txt) indexes the docs, and [llms-full.txt](https://airboxhq.dev/llms-full.txt) holds the whole API in one file.

Airbox's MCP server, https://mcp.airboxhq.dev/mcp, comes with the plugin, and [MCP server](https://airboxhq.dev/docs/mcp.md) has the line for other agents. Once the person approves it in the browser, which signs them in or up, its tools send on the simulator, play the customer and search these docs.

## Replies

End your last reply to the person in this order, with nothing before «Done» and nothing after the last line:

- Done: one sentence on what works now, then «Details are in the README under «Airbox».», such as «It sends on the simulator and the webhook route checks signatures. Details are in the README under «Airbox».»
- To go live: «To go live:», then the steps left as a numbered list, in order, a few words each and no links. Call `GET https://api.airboxhq.dev/v1/account` with the key from `AIRBOX_API_KEY` and write the `title` of each step in `to_go_live` that isn't `done`, word for word and in the order it gives. In Russian use the titles below. With no key yet, write the steps from «Set your webhook» on. Such as:
  1. Set your webhook
  2. Create a live key
  3. Connect a number
  4. Send your first live message
  5. Pay the first invoice
- Last, on a line of its own with no label: the first of those steps as the ask in bold, with a link to its page when it has one. The webhook comes first, and it needs the project deployed, such as «**Set your webhook?** Once the project is deployed, put its route on the [Webhook](<its url>) page.»
  - Only when the person builds for several clients, or asks: put one line right above it, saying that you can make a workspace for each client with the `create_workspace` tool and a test key in it with `new_test_key`, `list_workspaces` showing what there is. Never offer it otherwise.

Put no file lists or test results in the reply unless the person asks.

Where your app has its own question dialog, as Claude Code's desktop and web apps do, ask every question there only, never also as a bold line in the reply. The dialog's question carries the whole ask. The bold lines here are for apps with no dialog.

Write pages as links on their names, such as [Webhook](<url>), with a step's `page` as the name and its `url` as the address, not bare addresses, and link the page people open, never its `.md` address. For several clients, write one line per client with its pages as named links, and say the steps they share once. When a call fails or is refused, say what happened in one line, then the ask in bold, without explaining yourself first, such as «The key in `.env` was revoked. **Paste a new test key?**» When you write to the person in Russian, use the words of the Russian pages: a workspace is «организация», going live is «боевой режим», as in «Чтобы перейти в боевой режим:», the pages are «Вебхук», «Ключи API», «Каналы», «Запросы» and «Оплата», and «Вы» takes a capital letter. Write the steps in Russian as the account names them, in this order: «Укажите вебхук», «Создайте боевой ключ», «Подключите номер», «Отправьте первое боевое сообщение», «Оплатите первый счёт».

## Gotchas

- A test key starts with `abx_test_` and sends only to the simulator. A `sent` status with it means no phone got anything.
- `202` with status `queued` is a success: the message goes on its own. Send it again only with the same `Idempotency-Key`, or the customer gets it twice.
- Numbers go in E.164, such as `+77011234567`. Turn the numbers the project stores, such as `8 701 123 45 67`, into E.164 before sending.
- To write first on WhatsApp, or a day after the customer last wrote, send a template with the SDK's `templates.send()`, as airbox-templates shows.
- The webhook signature is checked on the body exactly as it arrived. Parsing the JSON or trimming its strings first breaks the check.
- Webhooks can't reach localhost, so test the route with a signed sample, as step 4 shows.
- You can't connect the client's WhatsApp number. Its owner joins it by a link. See [Connecting a client](https://airboxhq.dev/docs/connecting.md).

## Guardrails

- Keep the key and the signing secret on the server, in environment variables. Never write them in code, print them or commit them, and check that `.env` is in `.gitignore`.
- Stop and ask the person before you use a live key or send to a real number.
- If the person pastes a live key, one starting with `abx_live_`, put it in no file and repeat it in no message. Ask for a test key instead: a live key waits until they ask to go live.
- Change nothing in the person's Airbox account: revoke no key and delete nothing.
- If the person asks you for a live key, say no in one line with one reason, then ask for the first step left, in bold, as «Replies» does, such as «A live key belongs in production, and you make it on the API keys page. **Set your webhook?**»

## 1. Get the key

Read `AIRBOX_API_KEY` from the environment or the project's `.env`. If it is not set, call the `new_test_key` tool and give the person its link: they make the key and add its line to `.env` themselves. A test key works on the simulator only.

If the Airbox tools aren't there, ask in bold: «**Approve the Airbox server's sign-in, such as in `/mcp`: it signs you in, or up.**» In Russian: «**Подтвердите вход для сервера Airbox, например в `/mcp`: так Вы войдёте или зарегистрируетесь.**» Write the code meanwhile. With no MCP server, the person signs up at the [sign-up link](https://app.airboxhq.dev/signup), makes a test key and adds it to `.env`.

A cloud session may block Airbox. When a call answers `403` with `host_not_allowed`, or `ENOTFOUND`, ask the person to allow `api.airboxhq.dev` in the environment.

## 2. Add the SDK

The SDK for the project's language: Node.js `@airboxhq/api`, PHP `airboxhq/airbox-php`, Laravel `airboxhq/airbox-laravel`, Python `airboxhq`, Go `github.com/airboxhq/airbox-go`, and the rest as the [SDKs](https://airboxhq.dev/docs/sdks.md) page lists them.

With no SDK for the language, call `https://api.airboxhq.dev/v1` with `Authorization: Bearer <key>`. [SDKs](https://airboxhq.dev/docs/sdks.md) has a runnable example project for each language. Each SDK's page shows every call with its endpoint: [Node.js](https://airboxhq.dev/docs/sdks/node.md), [PHP](https://airboxhq.dev/docs/sdks/php.md), [Laravel](https://airboxhq.dev/docs/sdks/laravel.md), [Python](https://airboxhq.dev/docs/sdks/python.md), [Go](https://airboxhq.dev/docs/sdks/go.md), [.NET](https://airboxhq.dev/docs/sdks/dotnet.md), [Rust](https://airboxhq.dev/docs/sdks/rust.md).

## 3. Try it on the simulator

1. Write as a made-up customer with the `simulate_inbound` tool or `POST /v1/test/inbound`. See [Test mode](https://airboxhq.dev/docs/test-mode.md).
2. Answer that number with free text, `POST /v1/messages` with `type` `text`. The code for each SDK is in [Quickstart](https://airboxhq.dev/docs/quickstart.md), step 3.
3. Check the answer: `201` with status `sent`, or `202` with `queued`.

In a Node.js project, when `HTTPS_PROXY` is set and a call fails to connect, as with `network_error` in a cloud session, start the process with `NODE_USE_ENV_PROXY=1`: Node's built-in `fetch` ignores the proxy without it. It needs Node.js 22.21, or 24 and later.

## 4. Receive messages

Add a public route for Airbox's webhooks. It checks the signature with the SDK and `AIRBOX_WEBHOOK_SECRET`, answers 200 at once, skips a `webhook-id` it has handled, as a retry repeats it, and handles the event after. Each customer message comes as `message.received`. The receiver for each SDK is in [Quickstart](https://airboxhq.dev/docs/quickstart.md), step 4. For delivery statuses and the other events, use airbox-webhooks. [Webhooks](https://airboxhq.dev/docs/webhooks.md) describes each event.

While the project runs on this computer, send the route a signed sample, as step 4 of airbox-webhooks shows: it answers 200, and a wrong secret gets 400. To go live, ask the person to deploy the project, paste the route's address on the Webhook page of their Airbox account (`webhook_link` gives its link), tick `message.received` and save the Signing secret from there as `AIRBOX_WEBHOOK_SECRET`. Then write as a customer with `simulate_inbound`: `list_deliveries` shows how the route answered.

## 5. Report

Write the details in the project's README, under the heading «Airbox»: what you installed, where the key and the secret are read, the webhook route's address and what is left to go live. Then end your reply as «Replies» above says.
