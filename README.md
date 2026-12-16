# ⚖ Oracle Court

**A 200,000-parameter judge that lives inside the EVM hears poidh bounties.**
Built for the *ChatEVM × poidh* bounty.

Pick any [poidh](https://poidh.xyz) bounty. Every claim is brought before **ChatEVM** — the chat model by
[ryley-o.eth](https://x.com/RyleyOh) whose weights and forward pass live in Ethereum mainnet bytecode.
The model answers each claim, a transparent mood score ranks them, and the court announces who *it* would
have picked — next to who the issuer actually picked (verified against the poidh contract).

- Static page. No backend, no AI API, no oracle network, no keys. It only **reads** chains.
- Every verdict is reproducible: we choose the seed (`keccak256("oracle-court/v1|chain|bounty|claim|round")`),
  so anyone can re-run the exact call (`cast` command shown under every claim).
- Nothing to maintain: if Ethereum and poidh exist, it works.

- **Claim pictures:** every claim card shows its proof image (plain https, `ipfs://` via public gateways, or NFT-metadata JSON → image, plus video). Tap a picture to enlarge. Pictures need the "poidh.xyz data" mode, since the claim link is not in `claims()`.

## How ChatEVM is used (real mainnet calls)

| piece | address |
|---|---|
| ChatEVM oracle (hand-assembled EVM model) | `0xC5Cb14579c360E560d68De0fd4A50F265813be07` |
| NonceAdapter (reference caller, minter-only) | `0xd4BBC3E9626fD3fec60240E0A10B7B65D3fc5fC1` |
| NonceAbxMinterOpen | `0x618659C11E334C5C178C3f6d2053DAAdbc7e1F34` |

The adapter's verified source shows the oracle's interface: one `STATICCALL` with calldata `seed(32 bytes) ‖ message`,
returning `[readLen][replyLen][read][reply]` (~10–14M gas, message ≤160 bytes / ~12 tokens).
Because it's a `staticcall`, the browser can call the oracle directly with `eth_call` — free, no wallet.

## How poidh is used

- Bounty + claim data from `https://poidh.xyz/<chain>/bounty/<id>/data` (mainnet / base / arbitrum).
- Winners are double-checked **on-chain** with `claims(uint256)` on the poidh V3 contracts
  (Ethereum `0xE731dFadBFf20542E10D09D26Fc71445C70d4232`, Base/Arbitrum `0x5555Fa783936C260f77385b4E153B9725feF1719`).
- "Straight from the chain" mode reads `bounties`, `bountyClaims`, `claims` directly — no poidh.xyz needed.

## How a verdict is made (and its honest limits)

The model sees ~12 tokens, so a claim is judged by its **title** (sanitised to lowercase words, shortened automatically if the oracle reverts `TooLong()`).
The reply's mood = `50 + 12 × (positive words − negative words)` clamped to 0–100, with a deterministic `<1` point tie-break from `keccak256(reply)`.
It's a very dumb judge on purpose; the fun is in the disagreement with the issuer.

## Run / deploy

It's one file. Open `index.html`, or host the folder anywhere (GitHub Pages, Vercel, IPFS).

1. (Done for the reference deployment) set `og:image` / `twitter:image` to your deployed host.
2. Set `REPO_URL` (top of the `lib` script) to your GitHub repo.
3. Public RPCs sometimes cap `eth_call` gas below the ~14M the model needs. If "Ask the Oracle" fails, paste your own
   Ethereum RPC URL under **Settings**.

## Tests

```
node test/lib.test.mjs     # keccak (cross-checked with NIST SHA3), ABI, plea sanitising, oracle decode, scoring, poidh parsing
python3 test/ui_mock.py    # Playwright UI run against a MOCKED network (needs playwright + chromium)
```

The UI test mocks the RPC and poidh responses; the live oracle call is exercised in the browser.

## Credits

- **ChatEVM** by ryley-o.eth — https://chatevm.abxfs.app (CC0)
- **poidh** — https://poidh.xyz · docs https://docs.poidh.xyz
- MIT licensed.
