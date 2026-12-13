# ClaimCheck — GenLayer Intelligent Contract

ClaimCheck is a simple, useful Intelligent Contract for checking a claim against a source link.

Anyone can submit:
- a short claim (5–500 characters), and
- a public source URL.

GenLayer validators fetch the source, ask an LLM to judge it, and agree on one verdict stored on-chain:

- `SUPPORTED` — source clearly says the claim is true
- `REFUTED` — source clearly says the claim is false
- `UNCLEAR` — source does not settle it

## Why GenLayer?

A normal smart contract cannot read a web page or understand language. ClaimCheck uses GenLayer's non-deterministic execution: the leader fetches the page and calls an LLM, validators independently repeat the check, and only an agreed label is stored. Returning one small label (not free text) makes validator consensus practical.

## Contract

`contracts/claim_check.py`

Methods:
- `check_claim(claim, source_url) -> str` — run a check, store and return the verdict
- `get_last() -> str` — last verdict
- `get_total() -> u256` — number of checks done
- `get_last_claim() -> str`
- `get_last_source() -> str`

Safety notes:
- Claim and URL length/format are validated.
- Page text is truncated to 5,000 characters.
- The prompt tells the model to ignore instructions inside the source text (prompt-injection guard).
- Off-list LLM labels are rejected; validators also reject off-list leader results.

## Deploy in GenLayer Studio

1. Open https://studio.genlayer.com/contracts
2. Create a new contract and paste `contracts/claim_check.py`.
3. Deploy (no constructor arguments).
4. Call `check_claim` with e.g. claim `"GenLayer contracts are written in Python"` and source `https://docs.genlayer.com/FAQ`.
5. Read the verdict with `get_last()`.

## Example

Claim: `GenLayer Intelligent Contracts are written in Python`
Source: `https://docs.genlayer.com/FAQ`
Expected verdict: `SUPPORTED`

## Status

Built for the GenLayer Portal Builder contribution (Projects).

**Deployed on GenLayer StudioNet (13 Dec 2026):** contract `0x95fE1c3966322957Bb67dE54f3a0dcB62866B4d0` — explorer: https://explorer-studio.genlayer.com/address/0x95fE1c3966322957Bb67dE54f3a0dcB62866B4d0
Deploy tx: `0x63fc02d93942416adcf8395844a8d889b485c5fb91a5394986ad073bc32e14db`. Test `check_claim("GenLayer Intelligent Contracts are written in Python", "https://docs.genlayer.com/developers/intelligent-contracts/introduction")` returned **SUPPORTED** (tx `0xfd810a4afecc4b2f0f62db0d4bc5cf3757c080407fafb0f1c480b75495c4030b`); `get_total()` = 2 after two test checks.

## License

MIT
