# Eklavya Shetty

I build AI agents that do one job properly: answer customers, qualify leads, read documents, follow up, and hand over to a person when they should. Hard rules (totals, handoffs, limits) live in code, and a person approves anything that leaves.

## Try them

| Demo | What it does | Code |
|---|---|---|
| [Ivy](https://agent.allforone.co.in) | Enquiry agent for a made-up Perth renovator. Answers from a knowledge base, books site visits, follows up on quiet leads, hands urgent messages to a person. Owner console at [/console](https://agent.allforone.co.in/console). | [ivy-enquiry-agent](https://github.com/Jabu-codes21/ivy-enquiry-agent) |
| [Receipts reader](https://receipts.allforone.co.in) | Receipt photo in, expense row out (vendor, date, items, tax with the GST split, total). Sums are checked in code, blurry photos go to a person. | [receipts-reader](https://github.com/Jabu-codes21/receipts-reader) |
| Dictator | Hold-to-talk dictation for Windows: hold Right Alt, speak, let go. Free engines on your own accounts or fully local. I use it all day. MIT. | [dictator](https://github.com/Jabu-codes21/dictator) |
| [PO Desk](https://po.eklavyashetty.com) | Purchase-order approvals with an AI intake assistant and a split/duplicate order checker. | private |

**Tested, not just demoed:** Ivy ships with a red-team suite ([redteam.mjs](https://github.com/Jabu-codes21/ivy-enquiry-agent/blob/main/redteam.mjs), results in [TEST-REPORT.md](https://github.com/Jabu-codes21/ivy-enquiry-agent/blob/main/TEST-REPORT.md)); the receipts reader has a four-model bench ([BENCH.md](https://github.com/Jabu-codes21/receipts-reader/blob/main/BENCH.md)).

More, including the agents I run in production: [eklavyashetty.com/ai](https://eklavyashetty.com/ai/)

Usual stack: Claude and open models on Cloudflare Workers AI, Workers and Durable Objects, Next.js, Supabase, WhatsApp, Telegram and Slack.

Open to freelance and contract AI work: eklavya21@gmail.com
