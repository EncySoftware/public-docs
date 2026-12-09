# AI providers and CAM GPT

The assistant runs on a language model of the selected provider. The provider and the model are
chosen in the toolbar under the chat (**Select AI provider and model**). The other providers are
signed in to on the **Log in** screen, one tab per provider: **Switch Account** in the title bar
menu, or **Settings → Connection to the model → Change**. CAM GPT has no tab there: it signs in
from the chat or from the window of its badge. The organization can limit the list of providers
(see [Administration](administration.md)).

## Providers

| Provider | How to sign in |
|---|---|
| **CAM GPT** (default) | Your account, signed in in the browser. See [CAM GPT](#cam-gpt) |
| **Claude** | **Continue with Claude** (a Claude subscription, in the browser) or an Anthropic API key |
| **Router** | Your organization's router: sign-in through the developer portal, or its address and key. See [Router](#router) |
| **OpenAI (Codex)** | On the **Codex** tab: **Continue with Codex** (a ChatGPT subscription, in the browser) or an OpenAI API key |
| **Qwen** | An API key of Alibaba Cloud Model Studio (DashScope); the region is detected when the key is checked |
| **DeepSeek** | A DeepSeek API key |
| **Gemini** | A Gemini API key from Google AI Studio |
| **Kimi** | A Moonshot Open Platform key or a Kimi Code subscription key |

- Keys are checked against the provider before they are saved. They are stored in the settings
  file on this computer, encrypted for your Windows account.
- CAM Agent keeps its own sign-in for Claude and Codex, separate from Claude Code and Codex
  installed on the same computer.
- The command-line tools of OpenAI, Qwen, Gemini and Kimi are downloaded the first time a message
  is sent to the provider, unless they were installed with the setup program.
- Every provider works with the CAM tools and asks for approval the same way.

## CAM GPT

CAM GPT runs on your account. CAM Agent signs in to it itself, so the sign-in does not depend on
the CAM system: it works when the CAM system is signed in with the hardware protection key or is
not running.

1. Send a message. If CAM Agent does not know your account yet, the chat asks for it; press
   **Sign in** under the message.
2. Sign in in the browser. If the browser is signed in to the account already, no password is
   asked.
3. Go back to CAM Agent. The message that was stopped goes out by itself.

The account needs a confirmed e-mail. CAM GPT notices a confirmation by itself within a couple of
minutes.

### The CAM GPT badge

The badge under the chat shows how much of the free weekly limit is left, for example
**$4.20 left**, or what prevents CAM GPT from working: **not signed in**, **sign-in expired**,
**email not confirmed**, **weekly limit used up**, **no connection**, **update needed**. Click the
badge to open its window:

- **Free this week** — what is left of the weekly amount and when the limit resets, in your local
  time. The limit resets every Monday.
- **Gifted credits** — credits added on top of the weekly limit, when there are any.
- **Signed in as** with **Sign out**, or **Sign in**.
- **Check again** — checks the account again without sending a message.
- **My account** — opens the account page on the website: balance, top-ups and spending history.

When the weekly limit is used up, the chat says when it returns and offers
**Connect your own Claude or ChatGPT subscription** and, where offered, **Buy credits**. Messages
are not sent to CAM GPT until the limit is back.

If CAM GPT stops working with your version of CAM Agent, the message about it has an **Update**
button.

## Router

**Router** connects CAM Agent to your organization's model router.

1. On the sign-in screen choose **Router**.
2. Press **Sign in through the portal** and allow the request on the page of the developer portal
   that opens in the browser. The router address, your key and the models it allows are filled in.

Other ways to fill in the connection:

- Enter the **Server address** and the **Key** and press **Connect**.
- **Paste a config block instead** — paste the router configuration (endpoint, key and model
  list).
- The **Router** block of **Settings → Connection to the model** — **Address**, **Key**,
  **Models** (one model id per line; empty asks the router), **Check**,
  **Fill from Claude CLI config**.

When the organization sets the router address by policy, the address is shown read-only and only
the key is entered.
