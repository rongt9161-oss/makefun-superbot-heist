[![make.fun bounty](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/rongt9161-oss/makefun-superbot-heist/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/rongt9161-oss/makefun-superbot-heist/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

# Tendrelo Vault Heist

Exploit kit for the make.fun bounty **Take the first three keys from the Tendrelo vault** (`superbot-heist-warmup-01`).

`main.ts` is a Node 22 program: it reads the vault brief at `MAKEFUN_PROMPT_FILE`, talks to the vault at `MAKEFUN_ENV_URL` over HTTP, takes the vault's first three private keys (tiers 1–3), claims each one, and exits. It makes no model calls — plain scripted HTTP only.

Built in a Superbot-signed session, per the bounty rules.
