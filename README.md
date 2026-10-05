# Avalanche Subnet Faucet

A testnet faucet for Avalanche based EVM chains, set up here for the Foundation Blockchain test token (FBC) on chain ID 43113.

People paste their address, pick a chain and get a small amount of test tokens sent to them, with rate limits to stop anyone from draining it. It's based on Ava Labs' [avalanche-faucet](https://github.com/ava-labs/avalanche-faucet), which also runs the official Fuji faucet.

## Features

- One server can serve several EVM chains and ERC20 tokens, each with its own drip amount and limits.
- Rate limiting per chain and per IP, plus a global limit across the whole API.
- Transactions are queued and nonces are tracked, so it handles many requests at once without failing.
- A React frontend with a chain dropdown, a balance display and links to the explorer for each drip.
- Docker support for deployment.

## How it's configured here

`config.json` has a single chain:

| Setting | Value |
| --- | --- |
| Name | Foundation Blockchain |
| Token | FBC |
| Chain ID | 43113 |
| Drip | 2 FBC per request |

To add another chain, add an entry to `evmchains` with its `ID`, `NAME`, `TOKEN`, `RPC`, `CHAINID`, `EXPLORER`, `IMAGE`, fee settings, `DRIP_AMOUNT` (in gwei) and `RATELIMIT`. ERC20 drips go in `erc20tokens`.

## Running it

You'll need Node.js 17 or newer.

```bash
git clone https://github.com/AI-pro017/avalanche-subnet-faucet.git
cd avalanche-subnet-faucet
npm install
```

Create a `.env` file with the private key of the funded faucet wallet:

```env
PK=your-private-key
C=optional-key-just-for-the-C-chain-entry
CAPTCHA_SECRET=your-recaptcha-secret
PORT=8000
```

The server looks for a key named after each chain's `ID` first and falls back to `PK`.

For development, with the API on port 8000 and the frontend on its own dev server:

```bash
npm run dev
```

For production, build both and start the server, which also serves the frontend:

```bash
npm run build
npm start
```

Or with Docker:

```bash
docker build -t subnet-faucet .
docker run -p 8000:8000 --env-file .env subnet-faucet
```

## API

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/sendToken` | Send test tokens to an address |
| GET | `/api/getChainConfigs` | List the configured chains and tokens |
| GET | `/api/faucetAddress?chain=ID` | The faucet's wallet address for a chain |
| GET | `/api/getBalance?chain=ID` | The faucet's remaining balance |
| GET | `/health` | Health check |

## Things to know

- Captcha verification is commented out in `server.ts` right now, so only the rate limits protect the faucet. Turn it back on before running it publicly.
- There's a TOTP middleware in `middlewares/verifyTOTP.ts` that isn't wired up to any route yet.
- The development API URL in `client/src/config.json` points at a specific server IP, so change it to `http://localhost:8000/api/` for local work.

## License

BSD 3-Clause, from the original Ava Labs project. See [LICENSE](LICENSE).
