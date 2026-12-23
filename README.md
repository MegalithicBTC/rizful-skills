# Rizful skills

Give an AI agent its own Bitcoin Lightning wallet, with a spending limit the wallet enforces.

`rizful-wallet` is an [Agent Skill](https://agentskills.io) for OpenClaw, Hermes Agent, Claude Code and other agents that
read `SKILL.md`. With it, an agent can check its balance, pay Lightning invoices and addresses, make invoices, and buy
from APIs that charge over L402. It uses a [Rizful](https://rizful.com) vault through Nostr Wallet Connect (NWC).

There's no server to run and no channels to manage. The limit lives in the wallet, not in the prompt: when a payment
would go over the budget, Rizful refuses it, whatever the agent was told.

## 1. Get a code from Rizful

1. Sign up at [rizful.com](https://rizful.com) with an email and a password.
2. Menu, then **New Vault**: a vault only for the agent. Put in only what you'd let it spend.
3. In that vault, Menu, then **NWC Codes**:
   - **Get a code you can pay with**, New Connection, Edit: set a budget (from 10,000 sats, every 30 days or every year)
     and an expiry. This is the one for an agent that pays.
   - **Copy receive-only code**: for an agent that only gets paid. It can never spend.

[Every screen, with pictures](https://docs.megalithic.me/using-rizful/get-send-and-receive-nwc-code-from-rizful/).

## 2. Install the skill

**Hermes Agent**

```bash
hermes skills install MegalithicBTC/rizful-skills/skills/rizful-wallet
```

**OpenClaw**

```bash
git clone https://github.com/MegalithicBTC/rizful-skills.git
openclaw skills install ./rizful-skills/skills/rizful-wallet
```

**Claude Code, Codex, Cursor and others**

```bash
npx skills add MegalithicBTC/rizful-skills
```

## 3. Give the agent the code

Put it in the agent's settings as `NWC_URL`. Never paste it into the chat.

**Hermes Agent**, in `~/.hermes/.env`:

```bash
NWC_URL="nostr+walletconnect://..."
```

**OpenClaw**: open the Control UI, then Skills, then rizful-wallet, then **Save key**. Or in `openclaw.json`:

```json5
{
  skills: {
    entries: {
      "rizful-wallet": { env: { NWC_URL: "nostr+walletconnect://..." } },
    },
  },
}
```

That applies to agents running on the host. For a Docker sandbox, set `agents.defaults.sandbox.docker.env.NWC_URL`.

**Claude Code and others**: `export NWC_URL="nostr+walletconnect://..."` in the shell that starts the agent.

Then start a new session and ask: **"What's my Rizful balance?"**

## Safety

- The code is a key to the vault. Anyone who has it can spend up to its budget. Don't commit it or share it.
- Keep only spending money in the agent's vault. The most it can lose is what's in there or what's left of the budget,
  whichever is smaller.
- The skill tells the agent to ask before paying. The budget is what holds if it doesn't.
- Done with the agent? Delete the connection in Rizful, and the code stops working everywhere.

## What it runs

The skill is one Markdown file, with no code of its own. It has the agent run Alby's open-source
[`@getalby/cli`](https://github.com/getAlby/cli) through `npx`, pinned to version 0.10.2.

## Taking payments instead?

To accept Bitcoin and stablecoins on a website, use [OpenReceive](https://openreceive.org) with a receive-only code.

## License

[MIT-0](LICENSE)
