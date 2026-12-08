# Base<>Solana Bridge — relay CPI signer confusion (S1) fork/local PoC

Target: Solana bridge program `HNCne2FkVaNghhjKXapxJzPaBvAKDG1Ge3gqhZyfVWLM`
(Tier 1 asset "Base <> Solana Bridge", Cantina Coinbase bounty).
Base contracts: Bridge `0x3eff766C76a1be2Ce1aCF2B69c78bCae257D5188`,
BridgeValidator `0xAF24c1c24Ff3BF1e6D882518120fC25442d6794B`.

## The defect

`relay_message` executes the instructions carried by a proven
Base-to-Solana message through signed CPI. It signs with the per-sender
`bridge_cpi_authority` PDA, but it never checks that accounts marked as
signers inside those instructions are that PDA. Solana's runtime grants
signer privilege to the transaction's own signers through the CPI stack,
so an instruction that names the relay transaction's signer as a signer
executes with that signer's authority.

Creating a Base-to-Solana call message is permissionless (`bridgeCall`),
and the bridge's operating model is that an automated relayer submits
`relay_message` for proven messages (3,751 relays executed by the live
relayer `EMmcChD9btuHgHZdqyoWpUQhREAQFe3p9FtHkUYKvg3C` at census time).
A message whose instruction names that relayer's pubkey as signer is
authorized by the relayer's own relay transaction. No funds have been
lost yet: all 3,794 proven messages to date are plain transfers with
empty instruction lists, so the call path is live but unused.

## Cells (61 total, all PASS; S1 cells)

- **C35a** — proven message carries a system-program transfer of 1 SOL
  from the relayer to an attacker address; relay signed by the relayer
  executes it: attacker +1,000,000,000 lamports, relayer
  −1,000,005,000 lamports (1 SOL + fee).
- **C35b** (control) — instruction signed by the CPI authority PDA
  spends only the authority's own funds (intended behavior).
- **C35c** (control) — instruction naming an unrelated third party as
  signer fails with `PrivilegeEscalation`, `executed=false`.
- **C50** — CPI-originated `bridge_sol` spends the transaction
  signer's SOL (same primitive through a bridge instruction).

## Run

```
npm install
node cells.mjs
```

`bridge.so` / `base_relayer.so` are dumps of the deployed mainnet
binaries (program IDs above); cells run locally in LiteSVM. No mainnet
transactions are sent. Full cell table: `cell_table.md`.

## Fix

In `relay_message`, reject any instruction account with `is_signer` set
unless its pubkey equals the derived `bridge_cpi_authority` PDA for the
message sender. A matching signer allowlist in Base `SVMLib.validateIxs`
is a useful second layer.
