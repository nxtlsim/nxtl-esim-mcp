# Tools

All tools are served by the hosted server at `https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp`. Every tool carries a title and MCP annotations (read-only, destructive, open-world hints).

## Public (no sign-in)

| Tool | What it does |
|---|---|
| `nxtl_destination_rates` | NXTL data rates and partner networks for a destination |
| `nxtl_trip_data_estimate` | How much data a trip needs and what it would cost |
| `nxtl_device_check` | Whether a phone, tablet, laptop or hotspot supports eSIM |
| `nxtl_knowledge` | How-to and policy answers from NXTL's help knowledge |
| `nxtl_site_search` | Search nxtlsim.com (country guides, coverage, devices, help) |
| `nxtl_site_page` | Read one public nxtlsim.com page |
| `nxtl_currencies` | Currencies NXTL shows and bills in |
| `nxtl_support` | How to contact NXTL and where the help pages are |

## Your account (after sign-in, read only)

| Tool | What it does |
|---|---|
| `nxtl_account_summary` | Balance and benefits |
| `nxtl_list_esims` | Your eSIMs |
| `nxtl_esim_status` | Whether an eSIM is working, and which network it is on |
| `nxtl_usage_history` | Data used per day, country and network (up to 31 days) |
| `nxtl_balance_activity` | Why your balance changed, top-ups and spending |
| `nxtl_orders` | Orders, payment status and invoices |
| `nxtl_usage_limits` | Spending limits on the account or one eSIM |
| `nxtl_auto_topup_status` | Auto top-up on/off, threshold and amount |
| `nxtl_installation_guidance` | Help installing or re-installing an eSIM (never returns activation codes) |
| `nxtl_membership_benefits` | What Premium or Founder status gives you |
| `nxtl_account_links` | Where to find things in your account on nxtlsim.com |
| `nxtl_account_capabilities` | What the assistant can and cannot do with your account |

## Prepared actions (after sign-in; not in ChatGPT)

These prepare a link or a preview. You review and pay or confirm on nxtlsim.com; the assistant never charges a card or spends your balance.

| Tool | What it does |
|---|---|
| `nxtl_prepare_topup` | Prepare a top-up link |
| `nxtl_prepare_esim_purchase` | Prepare a link to buy another eSIM |
| `nxtl_plan_options`, `nxtl_prepare_plan` | Show the optional plans and prepare a plan link |
| `nxtl_premium_savings` | Estimate whether NXTL Premium would save you money |
| `nxtl_purchase_status` | Check a prepared purchase |
| `nxtl_preview_action`, `nxtl_confirm_action` | Preview a small account change, then confirm it |
| `nxtl_rewards_summary`, `nxtl_token_redeem_preview` | Rewards and token balance |
| `nxtl_dismiss_suggestion` | Stop a suggestion from coming back for a while |

NXTL for Business members also get read-only company tools (eSIMs, usage, invoices, alerts) within the permissions of their role.
