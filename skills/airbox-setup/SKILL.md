---
name: airbox-setup
description: Adds Airbox to this project so it sends and receives WhatsApp and Instagram messages through Meta's official API. Installs the SDK, reads the key from AIRBOX_API_KEY, tries a message on the simulator and adds a webhook route that checks signatures and receives customers' messages. Use it when asked to connect WhatsApp or Instagram, or to set up Airbox. To write to customers who have not written in a day use airbox-templates, and for delivery statuses and every other webhook event use airbox-webhooks.
---

# Set up Airbox

Read this file whole, such as with `curl -fsS https://airboxhq.dev/agent-setup/SKILL.md`: a summary drops the reply rules below.

Airbox is one REST API for WhatsApp and Instagram messages. Read the gotchas, then follow the steps in order. [llms.txt](https://airboxhq.dev/llms.txt) indexes the docs, and [llms-full.txt](https://airboxhq.dev/llms-full.txt) holds the whole API in one file.

Airbox's MCP server, https://mcp.airboxhq.dev/mcp, searches these docs and sends on the simulator from your own tools, once the person approves it in the browser. [MCP server](https://airboxhq.dev/docs/mcp.md) has the line for each agent.

## Replies

End your last reply to the person in this order, with nothing before «Done» and nothing after the last line:

- Done: one sentence on what works now, then «Details are in the README under «Airbox».», such as «It sends on the simulator and the webhook route checks signatures. Details are in the README under «Airbox».»
- To go live: «To go live:», then the steps left as a numbered list, in order, a few words each and no links. Run `npx -y @airboxhq/cli@latest workspaces current` and write the `title` of each step that isn't `done`, word for word and in the order it gives. After a claim with `--lang` the titles come in the person's language. Before the claim they come in English, so in Russian use the titles below. With no workspace, as when sign-up didn't happen, don't run that command and don't copy the example below: the first step is «Sign up», in Russian «Зарегистрируйтесь», then the steps from «Set your webhook» on, and never «Claim the workspace». The README's list of what is left follows the same rule. The ask is then to sign them up, as step 1 asks it, unless step 1 gives another. Such as:
  1. Claim the workspace
  2. Set your webhook
  3. Create a live key
  4. Connect a number
  5. Send your first live message
  6. Pay the first invoice
- Last, on a line of its own with no label: the first of those steps as the ask in bold, with a link to its page when it has one. If you signed up yourself and they haven't claimed the workspace yet: «**Send me your email to claim the workspace.** Otherwise it's deleted on <the day signup printed, without the time, such as 16 December>.» After the claim the webhook comes first, and it needs the project deployed, such as «**Set your webhook?** Once the project is deployed, put its route on the [Webhook](<its url>) page.»
  - Only when the person builds for several clients, or asks: put one line right above it, saying that after the claim you can make a workspace and a key for each client, with `npx -y @airboxhq/cli@latest workspaces list`, `workspaces create <name>` and `keys create --workspace <id> --env <file>`. Never offer it otherwise.

Put no file lists or test results in the reply unless the person asks.

Where your app has its own question dialog, as Claude Code's desktop and web apps do, ask every question there only, never also as a bold line in the reply. The dialog's question carries the whole ask, such as the day the workspace is deleted. The bold lines here are for apps with no dialog.

Write pages as links on their names, such as [Webhook](<url>), with a step's `page` as the name and its `url` as the address, not bare addresses, and link the page people open, never its `.md` address. The claim link is the one exception: write it out in full, so the person can copy it into the browser they sign in with. For several clients, write one line per client with its pages as named links, and say the steps they share once. When a call fails or is refused, say what happened in one line, then the ask in bold, without explaining yourself first, such as «The key in `.env` was revoked. **Paste a new test key?**» When you write to the person in Russian, use the words of the Russian pages: a workspace is «организация», the claim is «подтверждение», going live is «боевой режим», as in «Чтобы перейти в боевой режим:», the pages are «Вебхук», «Ключи API», «Каналы», «Запросы» and «Оплата», and «Вы» takes a capital letter. Before the claim, write the steps in Russian as the account names them, in this order: «Подтвердите организацию», «Укажите вебхук», «Создайте боевой ключ», «Подключите номер», «Отправьте первое боевое сообщение», «Оплатите первый счёт».

## Gotchas

- A test key starts with `abx_test_` and sends only to the simulator. A `sent` status with it means no phone got anything.
- `202` with status `queued` is a success: the message goes on its own. Send it again only with the same `Idempotency-Key`, or the customer gets it twice.
- Numbers go in E.164, such as `+77011234567`. Turn the numbers the project stores, such as `8 701 123 45 67`, into E.164 before sending.
- To write first on WhatsApp, or a day after the customer last wrote, send a template with the SDK's `templates.send()`, as airbox-templates shows.
- The webhook signature is checked on the body exactly as it arrived. Parsing the JSON or trimming its strings first breaks the check.
- Webhooks can't reach localhost, so test them with `webhooks listen`, as step 4 shows.
- You can't connect the client's WhatsApp number. Its owner joins it by a link. See [Connecting a client](https://airboxhq.dev/docs/connecting.md).

## Guardrails

- Keep the key and the signing secret on the server, in environment variables. Never write them in code, print them or commit them, and check that `.env` is in `.gitignore`.
- Stop and ask the person before you add the MCP server, use a live key or send to a real number.
- If the person pastes a live key, one starting with `abx_live_`, put it in no file and repeat it in no message. Ask for a test key instead: a live key waits until they ask to go live.
- Change nothing in the person's Airbox account: revoke no key and delete nothing.
- If you sign up yourself, ask the person before you start the claim. Never type or guess the code: write the link, the code and the person's email in your reply, and the person types the code. Never make a live key.
- If the person asks you for a live key, say no in one line with one reason, then ask for the first step left, in bold, as «Replies» does, such as «A live key belongs in production, and you make it on the API keys page after the claim. **Send me your email to claim the workspace.**»
- Never offer to read the person's mail or open the confirmation link for them: confirming the email and typing the code are theirs alone.

## 1. Get the key

Read `AIRBOX_API_KEY` from the environment. If it is not set and the MCP server is connected, call `new_test_key` and give the person its link: they make the key and add its line to `.env` themselves.

With neither, ask the person before you sign them up. Write one line on what's done so far, with no report, list or headings, then ask once, in one short question: «**Sign up a free test workspace for you? It's test only and deleted in 72 hours unless you claim it.**» In Russian: «**Зарегистрировать для Вас бесплатную тестовую организацию? Она только для тестов и удалится через 72 часа, если Вы её не подтвердите.**» When they say yes, sign up with the Airbox CLI: `npx -y @airboxhq/cli@latest signup --name "<your product>, <the project>"`, such as `--name "Claude Code, shop-backend"`. It saves a test key in `.env` as `AIRBOX_API_KEY` and keeps the claim token outside the project. The workspace works in test mode only. To go live, the person claims it first: unclaimed, it's deleted after 72 hours. When they agree, ask for their email and run `npx -y @airboxhq/cli@latest claim <their email>` in the background. If the person writes in a language other than English, pass it with `--lang`, such as `--lang ru`, so the link and the pages come in it. Reply to the person in their language, in this shape, with nothing else but that you'll report when it goes through: the link on a line of its own, then «Sign up or sign in as **<their email>**: the link works only for that address. A new account confirms the email first.», then «Code: **<the code>**, until <the time the command printed, such as 14:05>.» With `--lang ru` the command prints these lines in Russian: send them as they are. When you write to the person in Russian, use the words of the Russian pages: a workspace is «организация», the claim is «подтверждение», going live is «боевой режим», as in «Чтобы перейти в боевой режим:», and «Вы» takes a capital letter. Then wait for the command to end. The key in `.env` keeps working after the claim. Exit code 3 means the code ran out or was typed wrong five times, as its message says: tell the person which in one line, then run `npx -y @airboxhq/cli@latest claim --new` for a new link and code, and reply in the same shape. When the person asks for a new code, run `claim --new` too. After an interruption, such as a new session, run `npx -y @airboxhq/cli@latest claim` with no email first: it shows the open claim again or finishes it. If the CLI can't run or has no `signup`, follow [Agent sign-up](https://airboxhq.dev/docs/agent-signup.md) by hand.

A cloud session may block Airbox. When a call answers `403` with `host_not_allowed`, or `ENOTFOUND`, and your platform lets you propose a change to the environment, as Claude Code on the web does, ask to allow `app.airboxhq.dev` and `api.airboxhq.dev` in one change, then sign up as above. Don't follow the sign-up by hand meanwhile.

Only when you can't propose a change, give the person the [sign-up link](https://app.airboxhq.dev/signup) and ask in bold, in place of the ask in «Replies»: «**Add your test key to the environment's variables as `AIRBOX_API_KEY`, allow `airboxhq.dev` and `api.airboxhq.dev`, and start a new session.**» In Russian: «**Добавьте тестовый ключ в переменные окружения как `AIRBOX_API_KEY`, разрешите домены `airboxhq.dev` и `api.airboxhq.dev` и начните новую сессию.**» Write the code meanwhile, and leave the simulator for the session with the key.

## 2. Install the SDK

Install the SDK for the project's language:

- Node.js: `npm install @airboxhq/api`
- PHP: `composer require airboxhq/airbox-php`
- Laravel: `composer require airboxhq/airbox-laravel`
- Python: `pip install airboxhq`
- Go: `go get github.com/airboxhq/airbox-go`
- .NET: `dotnet add package AirboxHQ`
- Rust: `cargo add airboxhq`

With no SDK for the language, call `https://api.airboxhq.dev/v1` with `Authorization: Bearer <key>`. [SDKs](https://airboxhq.dev/docs/sdks.md) has a runnable example project for each language. Each SDK's page shows every call with its endpoint: [Node.js](https://airboxhq.dev/docs/sdks/node.md), [PHP](https://airboxhq.dev/docs/sdks/php.md), [Laravel](https://airboxhq.dev/docs/sdks/laravel.md), [Python](https://airboxhq.dev/docs/sdks/python.md), [Go](https://airboxhq.dev/docs/sdks/go.md), [.NET](https://airboxhq.dev/docs/sdks/dotnet.md), [Rust](https://airboxhq.dev/docs/sdks/rust.md).

## 3. Try it on the simulator

1. Write as a made-up customer with `POST /v1/test/inbound`. See [Test mode](https://airboxhq.dev/docs/test-mode.md).
2. Answer that number with free text, `POST /v1/messages` with `type` `text`. The code for each SDK is in [Quickstart](https://airboxhq.dev/docs/quickstart.md), step 3.
3. Check the answer: `201` with status `sent`, or `202` with `queued`.

In a Node.js project, when `HTTPS_PROXY` is set and a call fails to connect, as with `network_error` in a cloud session, start the process with `NODE_USE_ENV_PROXY=1`: Node's built-in `fetch` ignores the proxy without it. It needs Node.js 22.21, or 24 and later.

## 4. Receive messages

Add a public route for Airbox's webhooks. It checks the signature with the SDK and `AIRBOX_WEBHOOK_SECRET`, answers 200 at once, skips a `webhook-id` it has handled, as a retry repeats it, and handles the event after. Each customer message comes as `message.received`. The receiver for each SDK is in [Quickstart](https://airboxhq.dev/docs/quickstart.md), step 4. For delivery statuses and the other events, follow airbox-webhooks or [Webhooks](https://airboxhq.dev/docs/webhooks.md).

While the project runs on this computer, run `npx -y @airboxhq/cli@latest webhooks listen --forward-to http://localhost:<the port it runs on>/<route>` in the background, such as `--forward-to http://localhost:3000/webhooks`. It saves the listen secret as `AIRBOX_WEBHOOK_SECRET` in `.env`, so restart the server if it is running. Then write as a customer again: `message.received` should reach the route, and listen's line should show 200. To go live, ask the person to deploy the project, paste the route's address on the Webhook page of their Airbox account, tick `message.received` and save the Signing secret from there as `AIRBOX_WEBHOOK_SECRET`.

## 5. Report

Write the details in the project's README, under the heading «Airbox»: what you installed, where the key and the secret are read, the webhook route's address and what is left to go live. Then end your reply as «Replies» above says.
