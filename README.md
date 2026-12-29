<p align="center"><img src="assets/nxtl-icon-dark-512.png" width="96" height="96" alt="NXTL eSIM"></p>

# NXTL eSIM MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-nxtlsim-nxtl-esim-mcp-3e0e10f4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-nxtlsim-nxtl-esim-mcp-3e0e10f4)

The official remote [Model Context Protocol](https://modelcontextprotocol.io) server of [NXTL](https://nxtlsim.com), a reusable pay-as-you-go travel eSIM for 180+ countries on 460+ partner networks.

Ask your AI assistant what mobile data costs at your destination, how much a trip needs, whether your phone supports eSIM, or why your NXTL balance changed.

```
https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp
```

| | |
|---|---|
| Transport | Streamable HTTP (hosted by NXTL, nothing to install) |
| Sign-in | OAuth 2.1 with dynamic client registration, only when a tool needs your account |
| Official MCP Registry | [`com.nxtlsim/esim`](https://registry.modelcontextprotocol.io/v0/servers?search=com.nxtlsim/esim) |
| Directories | [Claude connector directory](https://claude.ai/directory/nxtl-esim), [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6b08972c6c348191b7232ea49292755f) |
| Docs | [nxtlsim.com/mcp](https://nxtlsim.com/mcp/) |

This repository holds the public documentation and listing files for the hosted server. The server itself runs on nxtlsim.com; its source code is not published here.

## What it can do

**Without signing in**
- Look up NXTL's per-GB data rates and partner networks for any destination.
- Estimate how much data a trip needs, for one or several countries, and what it would cost.
- Check whether a phone, tablet, laptop or hotspot supports eSIM.
- Answer set-up and policy questions (installation, roaming settings, APN, hotspot) from NXTL's help knowledge, and search nxtlsim.com.

**After you connect your NXTL account**
- Read your balance, eSIMs, usage per day, country and network, orders and invoices, spending limits and auto top-up setting.
- Explain why your balance changed or why an eSIM has no data, from what NXTL has recorded.
- Prepare a top-up, a new eSIM or a plan as a link that you review and pay on nxtlsim.com. The assistant cannot charge your card, spend your balance or change your account on its own.
- NXTL for Business members get read access to their company's eSIMs, usage, invoices and alerts, within the permissions of their role.

In ChatGPT, NXTL reads information only: top-ups and purchases stay on nxtlsim.com or in the NXTL app.

See [docs/tools.md](docs/tools.md) for the full tool list.

## Connect

- **Claude:** open [NXTL eSIM in Claude's connector directory](https://claude.ai/directory/nxtl-esim) and click Connect.
- **ChatGPT:** open the [NXTL eSIM app](https://chatgpt.com/plugins/plugin_asdk_app_6b08972c6c348191b7232ea49292755f) and connect it.
- **Claude Code:**
  ```
  claude mcp add --transport http nxtl https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp
  ```
- **Agent skill & Claude Code plugin:** [`nxtlsim/nxtl-esim-skill`](https://github.com/nxtlsim/nxtl-esim-skill) (`SKILL.md` + `.mcp.json`).
- **Cursor, VS Code, Windsurf, Cline and others:** see [docs/clients.md](docs/clients.md).

When the client opens your browser, sign in to NXTL, tick what the assistant may see, and approve.

## Privacy and security

- You choose the permissions when you connect. Disconnect at any time in [My Account → Connected assistants](https://nxtlsim.com/my-account/nxtl-ai-connections/); access stops immediately.
- eSIM activation codes and QR codes are never shared with assistants.
- Payments always happen on nxtlsim.com, by you.
- [Privacy policy](https://nxtlsim.com/privacy-policy/) · [Terms](https://nxtlsim.com/terms-and-conditions/)

## Example questions

- "I'm spending 10 days in Japan. How much data will I need and what would it cost with NXTL?"
- "Does my Pixel 7 support eSIM, and can I use it as a hotspot for my laptop?"
- "Why did my NXTL balance go down yesterday?"
- "Is my NXTL eSIM connected right now, and which network is it on?"
- "Prepare a €20 top-up for my NXTL account."

## NXTL eSIM in Telegram

Buy a travel data eSIM for 180+ countries, top up, check usage and manage your eSIMs with [@NXTLeSIMBot](https://t.me/NXTLeSIMBot). [How to use NXTL in Telegram](https://nxtlsim.com/help/use-nxtl-in-telegram/) · [Telegram bot docs](https://github.com/nxtlsim/nxtl-telegram-bot).

## Support

Questions or problems: [nxtlsim.com/help/contact-support](https://nxtlsim.com/help/contact-support/) or open an issue in this repository.

Maintained by NXTL, MB.
