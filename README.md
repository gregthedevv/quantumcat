# Quantum Cat Swap

Swap Montra launch tokens on Elysium (chain 99901) straight through each token's Uniswap v4 pool.

- Single static page: `index.html` (inline CSS/JS, key art embedded).
- Token data: Montra public API (`https://api.montramarkets.xyz`).
- Swaps: Montra LaunchRouter, resolved from the Montra registry `0xF1E2FA75422F889e565F3142bdbf60B28dce2aa7`.
- Wallet: never connects automatically; connecting takes two wallet verifications (connection approval, then a free signed message).
- Reads: wallet provider, or the public RPC `https://rpc.elysium.kinetiq.xyz`.

## Deploy
Any static host works. On Vercel: import the repo, framework preset "Other", no build command, output directory `.`.

Test with a very small HYPE swap before going public. Not financial advice.
