> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Agetra Terminal

Agetra Terminal is a Binance Agent Wallet trading panel that runs locally.

This version only displays and handles verified tokens on BNB Smart Chain that match the **Binance Agent ID Exclusive specified template**; trading supports only the WBNB-denominated internal market for that template. It is not a site-wide Four.meme listing, and external-market trading after token graduation is not yet supported.

## Product interface

![Agetra Terminal product interface (demo mode)](./docs/images/agetra-terminal-demo.jpg)

*Demo mode uses snapshots of the currently available Test, Test2, Test3, and Test4 tokens to show the token radar, quick trade, and Agent wallet panel.*

## Windows users: download and double-click to use

Download from [GitHub Releases](https://github.com/pearl4979/agetra-terminal/releases):

- `Agetra-Terminal-v0.2.4-Windows-x64.zip`: Windows x64 portable version with Node.js and dependencies bundled.
- `SHA256SUMS.txt`: Use this to verify the SHA-256 of the downloaded files.

Do not choose GitHub's auto-generated Source code ZIP instead of the portable version. The portable package is not for macOS, Linux, or Windows ARM64.

1. **Fully extract** the ZIP into an ordinary local folder, such as `C:\Agetra`.
2. First double-click `演示.cmd`. The browser opens `http://127.0.0.1:4319` and uses offline snapshots, simulated balances, and orders for the Test-series tokens; no on-chain transactions are sent.
3. To view live data, double-click `启动.cmd`. The browser opens `http://127.0.0.1:4318`.
4. Keep the run window open; closing it stops the local service. Closing only the browser does not stop the service.

Each time you start through the portable launcher, real trading is off by default. If the browser does not open automatically, visit the local address above manually. Do not run the program directly inside the compressed archive preview window.

PowerShell command to verify the downloaded file:

```powershell
Get-FileHash .\Agetra-Terminal-v0.2.4-Windows-x64.zip -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` from the same Release.

## Wallet and scope of use

Viewing live on-chain data does not require connecting a wallet. To use wallet features, click the connect button in the panel and verify the official connection page and pairing code in the Binance App. Previewing custom contract trades also requires a valid Developer Mode, available quota, and sufficient balance; the App display and wallet responses are authoritative.

Every execution must be previewed first, then manually confirmed. Selling may first require an exact-quantity approval; after the approval completes, you must preview the sell again. If `UNKNOWN` appears or the App is waiting for confirmation, check the wallet and on-chain history first; do not repeatedly retry or delete order records to bypass the block. Closing the program does not cancel transactions that have already been submitted.

The program only listens on local addresses. Market data, simulation results, and trade receipts are read through BSC RPC; wallet preview and execution are invoked through the local Binance CLI. The terminal has no verified private broadcast or anti-sandwich channel.

For fuller operation and troubleshooting instructions, see [Usage tutorial](./使用教程.txt).

## RPC configuration

The default is `https://rpc-bsc.48.club`. Public RPC may be rate-limited or unavailable; first startup may also need to backfill historical blocks.

Click **RPC Node** in the top right (gear button on mobile):

1. Choose **Default node** or **Custom node**; for a custom node, enter an HTTPS RPC URL. API keys in the path or query parameters are supported.
2. Click **Test connection** to check BSC mainnet (Chain ID 56), the latest block and log-reading capability, and view response time.
3. Click **Save and apply**; live mode switches nodes immediately, with no restart. You can also click **Restore default node**.

![RPC node settings](./docs/images/agetra-rpc-settings.jpg)

The address input is hidden by default, and saved API keys are not echoed back. Configuration is saved locally in `.runtime/rpc-settings.json` and persists after restart; nodes saved in demo mode are used the next time you enter live mode. Switching nodes turns off the real trading switch and clears old previews; when unfinished orders exist, complete the check first before switching.

When running from source, you can also use `BSC_RPC_URL` in `.env`. Settings saved in the UI take precedence over environment variables; the node must support `eth_getLogs` and normal contract reads.

`.env` and `.runtime/rpc-settings.json` may contain your RPC service credentials; do not commit or forward them. Changing this URL changes the terminal's read and simulation channel; it does not mean the Binance wallet's transaction broadcast channel has changed.

## Run from source

Use Node.js 24; the Windows portable version is pinned to 24.14.0. The source package does not include a runtime or `node_modules`.

```sh
npm ci --ignore-scripts
npm run demo
```

Open `http://127.0.0.1:4319`. To view live data, run `npm start`; for first use, keep `ENABLE_LIVE_TRADING=false` in `.env.example`. Compatibility of the source on other systems has not been established as a release guarantee for this version.

Local simulation tests:

```sh
npm test
```

The repository provides a Windows / Node.js 24.14.0 test workflow that uses simulated wallets, simulated on-chain responses, and a local HTTP service. It does not configure wallet sessions or trading credentials, and does not run `verify:chain`. For test results, refer to the [Actions records](https://github.com/pearl4979/
尤其是 `@binance/agentic-wallet@1.11.0` 的包元数据标为 **UNLICENSED**。便携包保留该组件、元数据和许可声明；这不代表 Agetra 获得了 Binance 的许可、背书或合作关系。详见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
