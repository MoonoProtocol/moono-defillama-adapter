# Moono DefiLlama Adapter

This directory contains the TVL adapter payload intended for a PR to
`DefiLlama/DefiLlama-Adapters` as `projects/moono/index.js`.

## Mainnet Accounts

Program:

```text
moono1nEzk6NWAHzgFjeeSYn3WVtr3N2ZVArwsxrhFX
```

Quote vault accounts included in TVL:

| Asset | Mint | Quote vault | Quote vault token account |
| --- | --- | --- | --- |
| WSOL | `So11111111111111111111111111111111111111112` | `Dor7sETLfp4uxjkETvBRdJd4pYuiNAp8ZVrPzL9CD2Uo` | `9pqwgyK8Ffg4AMNkvkUsmVT2ZhCK8qVra1aYxmbv5gFc` |
| USDC | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | `6Mgt39gtfEMM5c21GAy6kaEHUgce12iUGYChiYfftgZF` | `8riWbxcL6Yt745y6gjpE4CP5cYCQwLNRPLttTZCi2AiB` |

PDA seeds:

```text
quote_vault       = ["quote_vault", quote_mint]
quote_vault_token = ["quote_vault_token", quote_mint]
```

## Methodology

TVL is gross LP-supplied quote liquidity tracked in Moono quote vault accounts:

```text
quote_vault.balance + quote_vault.borrowed
```

`balance` is idle quote liquidity still held by the vault token account.
`borrowed` is outstanding principal currently issued into open loans and not
physically present in the vault token account.

The adapter also exposes `borrowed` separately as:

```text
quote_vault.borrowed
```

This adapter intentionally does not depend on a Moono API. It reads Moono
quote vault accounts directly from Solana through DefiLlama's Solana helper.

## Submission

Copy `index.js` to:

```text
DefiLlama-Adapters/projects/moono/index.js
```

Then open a PR to `DefiLlama/DefiLlama-Adapters`.
