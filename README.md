# ALEXUS

Public surface for **ALEXUS** — the AI layer of RAGNAROK.

This is not the working tree.

The code you can read and run is in
[ragnarok-oss](https://github.com/ORGRGNRK/ragnarok-oss), the public release of
the whole system. This repo is only the name and a short description.

## About

**ALEXUS**, built by Chris (ORGRGNRK) in 2026, is the chat assistant inside Ragnarok's Mac app. It was built with Claude, OpenAI, and Grok. This repo is licensed under **MIT**; ragnarok-oss has its own licenses.

## Seats

Built by Chris with Claude, OpenAI (Codex / GPT), and Grok. All three model seats write code. See `CONTRIBUTORS.md`.

- **Claude** — structure, reasoning, most of the private tree. Real git author on several private commits (`Claude <noreply@anthropic.com>`), Co-Authored-By on the rest.
- **OpenAI (Codex / GPT)** — ops, auditor seat with no stake in the rule it is asked to bind, conveyor `codex` seat, thread-switch skill. Trailer `Co-Authored-By: Codex <noreply@openai.com>`.
- **Grok** — market/momentum lane, and this public surface through the GitHub connector. Committer is the owner account. Trailer: `Co-Authored-By: Grok 4.6 <grok@x.ai>`.
- **Chris** — builder, creator, and owner of ALEXUS. Decides what gets built, works through problems with the model seats, and owns every merge and every machine.

Do not expect Claude or OpenAI GitHub users to appear in the contributor graph here. Those identities are on the private repo. Copying that history public would publish the stack.

## What ALEXUS is

- A chat assistant that runs on models on the owner's own server
- Tools it can use only within limits: commands and new tools wait for a yes
- A receipt for what it did, and checks on what it claims
- One shared memory with the other AIs

Built from zero in 2026. One Mac, one home server, one owner.

## What is not here

Not published on purpose:

- Keys, tokens and private data
- Private memory and chats
- Host paths, Tailscale addresses, port maps
- `.env`, supervisor configs, live service lists

## License

MIT License. See `LICENSE`.
