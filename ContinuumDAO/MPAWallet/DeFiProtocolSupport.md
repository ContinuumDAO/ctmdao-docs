<!--
agent:
  task: defi-protocol-support
  audience: [human, ai-agent]
  playbook: https://docs.continuumdao.org/ContinuumDAO/MPAWallet/DeFiProtocolSupport
  externalAgentSection: for-ai-agents-defi-protocols
-->

## DeFi protocol support

MPA wallet can interact with selected web3 / DeFi protocols **directly** — through the **node app** multi-sign UI and through the built-in **AI agent** (continuum MCP: load a protocol pack, then use that protocol’s tools).

On-chain actions still go through your Group’s **MPC KeyGen** and multi-agree threshold — the same [MPC Accept/Reject loop](/ContinuumDAO/MPAWallet/MPCAcceptRejectLoop.md) as [manual Compose](/ContinuumDAO/MPAWallet/ComposeTransactionFlow.md) or [Foundry scripts](/ContinuumDAO/MPAWallet/ComposeTransactionFlow.md#foundry-script). Protocol flows often submit **batched** multi-transaction sign requests (Join → Execute → History). Protocol builds can set Purpose text and response time limits. ContinuumDAO does not hold keys or custody funds. Configuring the [AI harness](/ContinuumDAO/MPAWallet/AIHarness/Configure.md) is optional; protocol flows in the node app work without an agent.

Market-data-only feeds (for example CoinGecko or CoinMarketCap as optional MCP servers) are **not** listed below — those are chart / price sources, not execution protocols.

### Protocol modals — unified experience

Every supported protocol opens in the **same modal pattern** in the node app. You do not jump out to separate dApp sites or relearn a new layout for each venue — swaps, lending, staking, bridges, perps, options, prediction markets, and private balances all follow one wallet-native flow.

**How to open a protocol**

- **Assets tab** — click a **protocol shortcut** on an [asset row](/ContinuumDAO/MPAWallet/AssetManagement.md#asset-rows-assets-tab) when that token supports the integration (for example **Lido** on **ETH**, **Circle CCTP** on **USDC**, **Chainlink CCIP** on a reviewed token or the chain’s gas row, **Stargate** on a Stargate asset or the gas row for a native pool, **deBridge** on a deBridge token or the gas row when native gas is listed, **THORChain** on native gas or a listed pool token on Ethereum, BNB Smart Chain, Avalanche, or Base, **Derive** on fundable ETH / USDC / WETH / WBTC / HYPE rows, **Paradex** on Ethereum **ETH** and **USDC**, **Rysk** on Ethereum and HyperEVM native gas, WETH / WHYPE, USDT / USDT0, and listed collateral, **Aerodrome** on **Base**, **Trueo** on Base native ETH / USDC / TYD / TRUE / YES / NO, **Hyperliquid Outcomes** beside Hyperliquid perps on the Hyperliquid native-asset row, **Aave** / **Compound III** on supply/borrow markets for that asset, **Railgun** on an ERC-20 you want to shield)
- **Bitcoin** — on a mainnet [Compose Bitcoin row](/ContinuumDAO/MPAWallet/Bitcoin.md#thorchain-swap), the **THORChain** icon opens a swap from that KeyGen’s current Bitcoin address
- **Multi-sign / protocol UI** — browse available packs for the selected chain and KeyGen when you are not starting from a specific token row

**Shared steps (every pack)**

1. **Choose action** — supply, withdraw, swap, bridge, stake, open/close perp, buy/sell options, bet Yes/No, and so on (depends on the protocol)
2. **Review** — amounts, slippage, routes, health-factor or fee previews where the node provides them
3. **Confirm** — the node builds unsigned transaction(s), often as a **batch**, and creates a multi-sign request
4. **Join → Execute** — peers **Accept** or **Reject** on **Join**; the originator runs MPC signing and broadcast on **Execute** after threshold agreement

Layout, step order, and review screens stay **consistent across protocols**. Moving from **Aave** to **Uniswap** to **Circle CCTP** to **GMX** uses the same mental model: pick action, review, confirm, then the usual MPC custody loop. That unified DeFi surface — direct protocol access under threshold signing, without a browser extension holding a full private key — is a core strength of the MPA wallet.

The agent path mirrors the same packs: load a protocol via continuum MCP (`list_defi_protocols` / `load_defi_protocol`), then call that pack’s tools; built transactions still enter the same [Accept/Reject loop](/ContinuumDAO/MPAWallet/MPCAcceptRejectLoop.md).

See [Asset management — protocol modals](/ContinuumDAO/MPAWallet/AssetManagement.md#protocol-modals--unified-experience) for screenshots and the Assets-tab entry point.

---

### Supported protocols

Current packs: **Uniswap v4**, **Curve**, **Aerodrome** (Base), **Aave v4**, **Compound III**, **Euler v2**, **Morpho**, **Pendle**, **Lido**, **Ethena**, **Maple Syrup**, **Sky**, **GMX**, **Hyperliquid**, **Hyperliquid Outcomes**, **Arcus**, **Derive**, **Paradex**, **Rysk**, **Trueo**, **Circle CCTP**, **Chainlink CCIP**, **Stargate**, **deBridge**, **THORChain**, **Venice**, **Railgun**.

**Permissions / requirements** (human pre-flight): what must be configured before a flow can succeed, and what this integration does not include. Use the same label order when a line applies; omit a label if it does not apply to that protocol.

1. **Networks** — chains or environments where the pack runs in the node app  
2. **Secrets** — [AI Agent → Variables](/ContinuumDAO/MPAWallet/AIHarness/Configure.md#3-variables-mcp-servers-and-default-search) keys, or “None”  
3. **Setup** — one-time wallet, KeyGen, funding, or registration steps  
4. **Rules** — collateral, timing, bridge minimums, and similar product constraints  
5. **Not supported** — explicit out-of-scope for this MPA integration  

Agent tool ids, delivery kinds, and Variable anti-patterns live in [For AI agents — DeFi protocols](#for-ai-agents--defi-protocols), not in this column.

| Protocol         | Capabilities                                                                                                                                                                                                          | Permissions / requirements                                                                                                                                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Uniswap v4**   | Spot swaps; UniswapX limit orders (Ethereum mainnet); LP mint / increase / decrease / collect; pool OHLCV; agent TP/SL-style monitoring via cron (not a native Uniswap order type)                                    | **Networks:** Supported EVM chains in your node registry with RPC.<br>**Secrets:** `UNISWAP_API_KEY` in Variables for agent-driven quotes; optional `BITQUERY_API_KEY` / `THE_GRAPH_API_KEY` for some OHLCV / indexing paths.<br>**Setup:** Node RPC for swaps and LP.<br>**Rules:** UniswapX limits on Ethereum mainnet; some tokenized / permissioned pools require issuer KYC (check permissions in-app; use the apply link when shown).<br>**Not supported:** Trading permissioned pools without completing issuer KYC when the UI requires it. |
| **Curve**        | Spot swaps (Router NG quote → multi-sign)                                                                                                                                                                             | **Networks:** EVM chains in your node registry with RPC where Curve pools are routable.<br>**Secrets:** None.<br>**Setup:** Node RPC for Router NG quotes.<br>**Rules:** Pool routing is chosen by the node for the selected chain and pair. |
| **Aerodrome**    | Spot swaps (v2 + Slipstream); basic vAMM/sAMM LP add / remove; Slipstream CL mint / increase / decrease / burn; gauge stake / unstake; claim pool fees and AERO emissions; Coinbase B20 tokenized stocks (e.g. AAPLc) | **Networks:** Base (**8453**) only.<br>**Secrets:** None.<br>**Setup:** Node RPC on Base.<br>**Not supported:** veNFT lock / vote, Velodrome Superchain, Pool Launcher. |
| **Aave v4**      | Supply / withdraw, borrow / repay on a spoke; health-factor previews; collateral on/off, risk-premium refresh, and position-manager approval. **Aave Pro:** supply, borrow, and withdraw swaps, repay with supply, leverage, and liquidation of another position | **Networks:** Aave markets on chains enabled in your node build.<br>**Secrets:** None.<br>**Setup:** Node RPC on the target chain; supply collateral before borrowing.<br>**Rules:** Health-factor previews apply to borrow and withdraw. Aave Pro quotes an order, then you sign it and submit it. You cannot liquidate your own position.<br>**Not supported:** Markets or chains not enabled on your node. |
| **Compound III** | Isolated Comet markets: supply collateral / base (earn), withdraw / borrow, repay, claim COMP rewards; optional Bulker combined actions; native ETH wrap / unwrap                                                     | **Networks:** Ethereum, Base, Arbitrum, Optimism, Polygon, Mantle, Unichain, Linea — each must be in the node registry with RPC.<br>**Secrets:** None.<br>**Setup:** Node RPC on the Comet’s chain.<br>**Rules:** Collateral before borrow on isolated markets.<br>**Not supported:** Comets on chains you have not configured. |
| **Euler v2**     | Isolated lend / borrow; vault and collateral deposit / withdraw; repay; related claim / unlock flows in UI                                                                                                            | **Networks:** Supported EVM chains only.<br>**Secrets:** None.<br>**Setup:** Node RPC; use vault and asset addresses the UI exposes for that chain.<br>**Not supported:** Vaults or chains outside the node’s Euler integration. |
| **Morpho**       | Earn vault deposit / withdraw (incl. Robinhood Earn-style USDG where supported); Blue collateral / borrow / repay; Midnight fixed-rate lend / borrow / repay (take-only); Merkl claim                                 | **Networks:** Morpho products on chains in your node registry (Earn, Blue, Midnight as enabled in your build).<br>**Secrets:** None (the node calls Morpho APIs as needed).<br>**Setup:** Node RPC on the target chain.<br>**Rules:** Midnight flows are **take-only** — you accept existing offers, not post maker liquidity from this wallet.<br>**Not supported:** Maker posting on Morpho Midnight from this integration. |
| **Pendle**       | PT/YT/SY market browse and search; token ↔ PT/YT swaps (incl. points markets); mint / redeem PT+YT; add / remove AMM LP; redeem on-chain SY/YT/LP rewards; wallet LP reads (incl. matured markets)                    | **Networks:** Pendle-supported EVM chains that are also in your node registry with RPC (Pendle publishes chain lists via Pendle Core).<br>**Secrets:** None (Hosted SDK Convert).<br>**Setup:** Node RPC on the market’s chain.<br>**Not supported:** Pendle chains you have not added to the node registry. |
| **Lido**         | ETH stake; withdrawal request / claim; stETH ↔ wstETH wrap / unwrap                                                                                                                                                   | **Networks:** Primary stake, withdrawal, and wrap/unwrap on **Ethereum mainnet**.<br>**Secrets:** None.<br>**Setup:** Node RPC on mainnet for stake and redeem flows.<br>**Rules:** Other chains may only show **bridged** stETH / wstETH in the Assets tab.<br>**Not supported:** Full native Lido stake lifecycle on L2s where only bridged tokens appear. |
| **Ethena**       | USDe → sUSDe stake; redeem / cooldown / claim                                                                                                                                                                         | **Networks:** Primary stake and redeem on **Ethereum mainnet**.<br>**Secrets:** None.<br>**Setup:** Node RPC on mainnet.<br>**Rules:** Redeem follows Ethena cooldown and claim steps shown in the UI. |
| **Maple Syrup**  | Pool deposit; request redeem                                                                                                                                                                                          | **Networks:** Ethereum mainnet (and test networks where your node build enables them).<br>**Secrets:** None.<br>**Setup:** Pool and asset must be available in the node’s Maple configuration.<br>**Rules:** Redeem may be request-based rather than instant, per pool policy. |
| **Sky**          | Lockstake stake / draw / wipe / close / rewards; sUSDS deposit / redeem                                                                                                                                               | **Networks:** Ethereum mainnet.<br>**Secrets:** None.<br>**Setup:** Node RPC on mainnet. |
| **GMX**          | Perps increase / decrease / cancel (classic); GM deposit / withdraw; GMX stake / unstake; markets, prices, OHLCV, positions                                                                                           | **Networks:** Arbitrum and Avalanche.<br>**Secrets:** None.<br>**Setup:** Node RPC on the GMX chain; fund the GMX account through the pack’s deposit flow.<br>**Rules:** Classic (v1-style) perps and GM pool mechanics only.<br>**Not supported:** Express mode, 1CT subaccounts, GMX spot swaps. |
| **Hyperliquid**  | Perps (limit / close / cancel, leverage, TP/SL, trailing stop, replace stop or target on an open position); HIP-3 builder perps; spot ↔ perp USDC; Core spot ↔ HyperEVM USDC and HYPE on the same address; Arbitrum ↔ Hyperliquid USDC bridge; vaults; HYPE stake / delegate; HyperCore borrow / lend; markets, OHLCV, positions | **Networks:** Hyperliquid mainnet / testnet per your build; **Arbitrum** for the USDC bridge.<br>**Secrets:** None.<br>**Setup:** Your MPC wallet is the executor — no separate Hyperliquid signup or agent approval on Hyperliquid.<br>**Rules:** Bridge minimums and HyperEVM gas apply per Hyperliquid product docs. Core ↔ HyperEVM USDC and HYPE stay on the same address (separate from the Arbitrum bridge). Leave at least **0.001 HYPE** on HyperEVM when moving HYPE back to spot. Lend collateral is **HYPE** or **UBTC** and does not earn interest. Quote supply (**USDC**, **USDT0**, **USDH**) earns APR and does not add borrow capacity. Borrow when manual borrow is enabled.<br>**Not supported:** HIP-4 outcome / prediction markets (use **Hyperliquid Outcomes**). |
| **Hyperliquid Outcomes** | HIP-4 outcome markets: browse and search live markets, Yes/No prices and books, chance chart, settlement rules; limit bet (GTC / IOC / ALO); cancel; split quote into Yes+No; merge Yes+No back to quote; merge a question; negate. Positions and open orders from the info API | **Networks:** Hyperliquid mainnet (**999**) and testnet (**998**); same MPC address as Hyperliquid perps.<br>**Secrets:** None.<br>**Setup:** Shortcut beside Hyperliquid perps on the native asset row; no separate signup, KYC, or agent approval on Hyperliquid. Fund quote **USDC** via the existing Arbitrum USDC bridge (quote asset per market metadata).<br>**Rules:** Yes/No shares are HyperCore balances, not ERC-20s — do not add them to the node token list. Multi-sign requests expire after 30 minutes.<br>**Not supported:** Hyperliquid perps (use the **Hyperliquid** pack). |
| **Arcus**        | Perps place / close / cancel / leverage; spot stock-token RFQ; deposit / withdraw; perp + spot OHLCV; account reads                                                                                                   | **Networks:** Robinhood Chain (**4663**); chain must be in the node registry with RPC.<br>**Secrets:** None (Arcus API access comes from on-chain registration, not Variables).<br>**Setup:** **Paired secp256k1 + ed25519 KeyGens** in the same Group; complete API key registration in-app before first deposit or trade. |
| **Derive**       | Crypto and RWA options and perps. Options: chain, premium, delta, place / replace / offsetting close. Perps: place / reduce-only close / cancel; take-profit and stop are separate orders, including reduce-only protection on an open perp. Move collateral between subaccounts; withdraw to the KeyGen. RFQ and quote polling. Quote a vertical, straddle, strangle, calendar, or risk reversal without signing. Hedge residual option delta with the perp. Fund from Ethereum (action manager), Socket on Optimism / Base / Arbitrum, or the HyperEVM **HYPE** vault | **Networks:** Same MPC KeyGen EOA on every funding chain. Fund from Ethereum, Optimism, Arbitrum, Base, HyperEVM (**999**), or Sepolia (USDC). Orders settle on Ethereum **1** (Sepolia **11155111**). Derive L2 (**957**) is not an Assets-tab chain.<br>**Secrets:** None.<br>**Setup:** Fund via Assets shortcuts; first deposit creates the subaccounts. Markets come from the live risk universes (crypto vs RWA by universe name). A login-only session key signs request headers; orders, transfers, withdraws, RFQ, and block trades stay owner-signed.<br>**Rules:** `subaccountId` is required and is never `0`. Max leverage is on the instrument — there is no leverage setter. Standard vs portfolio margin is the manager. RWA hours are 23/5. A stale order nonce must be rebuilt. An order size off the amount step, outside the instrument minimum or maximum, or above free margin is refused before a sign request. Ethereum deposits use the action manager (Socket on Ethereum is closed).<br>**Not supported:** Spot market and lending; Polygon, Linea, and BSC funding. Options are not a [trade-idea](/ContinuumDAO/MPAWallet/TradeIdeas.md) venue. Perps are. |
| **Paradex**      | Crypto and RWA options and perps. Options: chain, premium, delta, place / modify / offsetting close. Perps: place / modify / close / cancel; CROSS leverage; TWAP; take-profit and stop, including reduce-only protection on an open perp. Deposit ETH or USDC from Ethereum. Markets, OHLCV, positions | **Networks:** Paradex mainnet. Fund from Ethereum **1** or Sepolia **11155111**.<br>**Secrets:** None.<br>**Setup:** Create a **stark** KeyGen (`stark` in `AllowedKeyTypeList`). Bind that KeyGen in the Paradex dialog. First use onboards the Paradex account, then auth. Deposit from the Ethereum **ETH** or **USDC** row with the secp256k1 KeyGen.<br>**Rules:** Orders are SNIP-12 signatures from the stark KeyGen. The JWT lasts about five minutes. CROSS margin only. Dated options cash-settle at expiry. Size and price use 8 decimals. An order size off the increment or above free collateral is refused before a sign request.<br>**Not supported:** Withdraw to Ethereum. RFQ. Trailing stop. Options are not a [trade-idea](/ContinuumDAO/MPAWallet/TradeIdeas.md) venue. Perps are. |
| **Rysk**         | Rysk Finance V12 covered calls and cash-secured puts. Options: expiry, live bid, delta, APY, size, approve collateral, and sign the sale. Positions are read-only. Margin approves the strike stable, then deposits or withdraws maker margin. A covered call in WETH or WHYPE wraps native gas only when that balance is short. Opening from the WETH or WHYPE row can unwrap back to ETH or HYPE, and offers to add that token when a settlement would return it and it is not on the Assets tab. | **Networks:** Ethereum (**1**) and HyperEVM (**999**), each in the node registry with RPC.<br>**Secrets:** None.<br>**Setup:** Shortcut on native gas, WETH / WHYPE, the strike stable (USDT / USDT0), and listed collateral such as wstETH, weETH, and rETH. No separate Rysk account.<br>**Rules:** You sell the option. The premium is paid in the strike stable when settlement is mined, and it is not extra collateral. A put locks quantity × strike in USDT or USDT0. A call locks the underlying. Collateral stays locked until expiry at 08:00 UTC and returns to the wallet, not maker margin. There is no withdraw-before-expiry. Settlement returns WETH or WHYPE as that token. The sale signature is valid for 60 seconds. Approve, wrap, and unwrap can use custom gas. The sale and maker transfer are EIP-712 and do not.<br>**Not supported:** Buying options. Premium LP and the maker auction in the wallet. V8 Accumulator vaults. USDC and stETH as collateral. Options are not a [trade-idea](/ContinuumDAO/MPAWallet/TradeIdeas.md) venue. |
| **Trueo**        | On-chain Yes/No prediction markets: search and trending, chance history, order book; wrap / unwrap USDC ↔ TYD; mint and burn YES+NO; buy or sell Yes/No; limit order and cancel; redeem the winner                                              | **Networks:** Base (**8453**) only.<br>**Secrets:** None.<br>**Setup:** Assets shortcuts on Base ETH, USDC, TYD, TRUE, and YES/NO rows. Collateral is **TYD** (wrap USDC into TYD). After a bet, add that market’s YES or NO token (18 decimals) to the node token list so balances show on the Assets tab.<br>**Rules:** Multi-sign requests expire after 30 minutes. New bets are refused when the market closes within 5 minutes. |
| **Circle CCTP**  | Cross-chain native **USDC** burn → mint (routes, fees, balance, status)                                                                                                                                               | **Networks:** CCTP-supported source and destination chains configured in your node registry.<br>**Secrets:** None.<br>**Setup:** Source-chain RPC; USDC on the source chain.<br>**Rules:** Destination signing and gas follow the forwarding path implemented in your node build.<br>**Not supported:** CCTP routes not implemented on your node yet. |
| **Chainlink CCIP** | Send the same token to another EVM chain. Pay the network fee in native gas or LINK. A gas-token send wraps the full amount; the destination receives the wrapped token | **Networks:** EVM source and destination chains in your node registry, same environment.<br>**Secrets:** None.<br>**Setup:** Source-chain RPC. The token must be a reviewed CCIP token on that chain.<br>**Rules:** A LINK fee approves the live quote plus 10%; unused LINK stays in the wallet. A native fee is the exact quote. Get Sig stops the request when a new quote is above the approved amount.<br>**Not supported:** Non-EVM destinations, extra message data, and token swaps. |
| **Stargate** | Taxi send of a Stargate pool, native pool, or Hydra OFT to another EVM chain. Native gas pays the message. A native-pool send includes the token amount in the same value | **Networks:** EVM chains the app already knows, for both source and destination.<br>**Secrets:** None.<br>**Setup:** Source-chain RPC. The token must be that Stargate asset on the source chain.<br>**Rules:** The wallet attaches the live messaging quote plus 50%. Unused fee returns to the wallet. Default slippage is 0.5% under the quoted amount-out. Get Sig stops the request when a new quote is above the attached fee, or the amount-out is below the slippage floor.<br>**Not supported:** Bus mode, ZRO fees, compose messages, chains whose endpoint charges an ERC-20 as the messaging fee, and token swaps. |
| **deBridge** | Same-asset DLN send to another EVM chain. A solver delivers the same symbol. Native gas pays a flat fee exactly. A native-token send includes the token amount in the same value | **Networks:** EVM source and destination chains in your node registry that deBridge lists.<br>**Secrets:** None.<br>**Setup:** Source-chain RPC. The token must be a deBridge token on that chain. The gas row is offered when native gas is listed.<br>**Rules:** A destination is offered when that chain has exactly one token with the same symbol. Native gas is not matched to a wrapped token. The flat fee is locked at build time and paid exactly; a surplus reverts. Get Sig does not re-quote it. The expected receive is after protocol, solver, and 15 bps of extra solver margin.<br>**Not supported:** Token swaps, non-EVM destinations, affiliate fees, referral codes, and external calls. |
| **THORChain** | Native swap of Bitcoin, native gas, or a listed pool token. Bitcoin pays the Asgard vault with an OP_RETURN memo. EVM calls the router `depositWithExpiry`. The quote shows the latest slippage, expected out, and fees | **Networks:** Bitcoin mainnet, and Ethereum (**1**), BNB Smart Chain (**56**), Avalanche (**43114**), and Base (**8453**), each EVM chain in the node registry with RPC.<br>**Secrets:** None.<br>**Setup:** Source-chain RPC for an EVM swap. A Bitcoin swap uses the KeyGen’s mainnet Compose address: P2WPKH for secp256k1, Taproot for **bitcoin-taproot**.<br>**Rules:** Destination assets in the wallet are **ETH.ETH**, **BSC.BNB**, **AVAX.AVAX**, **BASE.ETH**, and **BTC.BTC**. An EVM destination defaults to this KeyGen’s Ethereum address. An EVM-to-Bitcoin swap defaults to this KeyGen’s current Bitcoin address. A Bitcoin-to-Bitcoin swap leaves the recipient blank. The slippage limit defaults to **1%** and includes swap and outbound fees. The dialog shows the latest quote slippage. Amounts use at most 8 decimal places. **MAX** leaves the Bitcoin fee and the THORChain minimum, or **0.002** native gas on an EVM gas row. When the pool lists only wrapped gas, the swap wraps native gas, approves, then deposits. When this node has Bitcoin Core or a saved Bitcoin Core address, a Bitcoin swap uses the same security check as a checked Bitcoin transfer and is refused until that Core is online and caught up. Broadcast stops if the vault address changed or trading is halted.<br>**Not supported:** Bitcoin swaps to an ERC-20, affiliate fees, adding liquidity, and chains outside this list. |
| **Venice**       | Stake / unstake ladder for VVV / sVVV / DIEM (Base); staking reads; model catalog                                                                                                                                     | **Networks:** Base (**8453**).<br>**Secrets:** **`VENICE_API_KEY`** in Variables for the model catalog and API credits (linked to staked DIEM and your Venice account where applicable).<br>**Setup:** Node RPC on Base for on-chain stake / unstake.<br>**Rules:** Staking ladder applies to VVV, sVVV, and DIEM as shown in the UI. |
| **Railgun**      | Private ERC-20 balances. Shield tokens from the public MPC address into a **0zk** balance, transfer or call DeFi inside the pool, then unshield back to a public address. In-pool activity is hidden with zk-SNARK proofs. A broadcaster can submit the transaction so the public address does not pay gas. | **Networks:** Ethereum, Polygon, BNB Smart Chain, and Arbitrum, when that chain is in your node registry with RPC.<br>**Secrets:** None.<br>**Setup:** Node RPC on the target chain. Shield into the private balance before a private transfer or DeFi call.<br>**Rules:** Shield and unshield show the public address and amount. Only activity inside the pool stays private. A private spend may need a Private Proof of Innocence check before it can be submitted. |

### For AI agents — DeFi protocols

Use continuum MCP: `list_defi_protocols`, then `load_defi_protocol` before that pack’s write tools unless the tool docs say otherwise. Built transactions still use the [MPC Accept/Reject loop](/ContinuumDAO/MPAWallet/MPCAcceptRejectLoop.md). Prefer `list_defi_protocols` on the node as the source of truth for pack ids and chain lists when it disagrees with this page.

**General**

- Set optional third-party keys under **AI Agent → Variables** — see [Configure — Variables](/ContinuumDAO/MPAWallet/AIHarness/Configure.md#3-variables-mcp-servers-and-default-search).
- Preferred KeyGen and default Ed25519 signer still apply for management-signed steps. Paradex trades use the bound **stark** KeyGen, not the preferred secp256k1 key.
- [Trade ideas](/ContinuumDAO/MPAWallet/TradeIdeas.md) / `build_trade` do not replace protocol-specific placement tools unless a doc explicitly says they target that venue.

**Uniswap v4**

- Load the Uniswap pack before swap / LP / UniswapX write tools.
- Agent quotes that hit Uniswap’s API need **`UNISWAP_API_KEY`** in Variables.
- TP/SL-style monitoring is cron-driven agent logic, not a native Uniswap order type.
- Optional **`BITQUERY_API_KEY`** / **`THE_GRAPH_API_KEY`** only for indexing paths the node uses for some OHLCV flows.

**Derive**

- Load the Derive pack for options and perps. Do not route options through `build_trade`. Perps can: coin is `ETH-PERP` or `NVDA-PERP`, chain **1**, and `subaccountId` is required.
- Read `subaccountId` from account tools. Do not store it as an AI Agent Variable, and never pass `0`.
- The first private call is an owner login, then a session key with `trade:orderbook:all`. That key signs headers at POST and can submit option and perp orders. It cannot transfer, withdraw, or register another key. Orders, transfers, withdraws, RFQ, position transfers, and block trades are owner-signed EIP-712 (`derive_exchange`). Cancels are a group approval. A stale order nonce must be rebuilt. A key registered without the order-book scope has to be registered again, and that POST uses the owner login.
- Strategy templates (vertical, straddle, strangle, calendar, risk reversal) fill legs and do not sign. A book hedge buys or sells only the residual perp so option delta plus the open perp reaches the target (default flat). Below one amount step it returns the breakdown and does not submit.
- Protect an open perp with reduce-only take-profit and stop. A bracket also places a new entry. Take-profit and stop on a new order must sit on the correct side of the limit. A size the instrument or free margin cannot take is rejected with no sign request.
- Ethereum deposits go through the action manager. Socket is Optimism, Base, and Arbitrum. HyperEVM HYPE uses the LayerZero vault.

**Paradex**

- Load pack **`paradex`**. Do not route options through `build_trade`. Perps can: market is `BTC-USD-PERP` or `BTC`, chain **1**, and the bound **stark** KeyGen signs.
- Trading uses the stark KeyGen, not the preferred secp256k1 key. Deposit uses secp256k1 on Ethereum and `starkPubKey` from the stark KeyGen.
- First use: onboarding, then auth. After Execute the node caches the JWT. Re-auth when a private read says the JWT is missing. Do not store a trading session key.
- Protect an open perp with reduce-only take-profit and stop. A bracket also places a new entry. CROSS leverage is a JWT call. TWAP duration is 30 to 86400 seconds and a multiple of 30.
- Withdraw is a Starknet invoke and is not in this pack. List transfers instead.

**Rysk**

- Load pack **`rysk`**. Do not route these options through `build_trade`.
- Read assets and inventory, then request a quote for a listed expiry and USD strike. Pass the listed USD strike, not the 1e8 scaled value. The sale is a taker sell (`isTakerBuy` false).
- Approve MarginPool when allowance is short, then sign the Confirmation. For a covered call collateralized in WETH or WHYPE, set `wrapNative` so native gas covers only the shortfall. Approve is an EVM transaction. The Confirmation, maker transfer, and maker quote are EIP-712 (domain `rysk`, version `0.0.0`) and take no custom gas. Delivery kind **`rysk_v12`** sends the signature to Rysk.
- Maker margin is separate from sale collateral. Approve USDT on Ethereum or USDT0 on HyperEVM, then deposit or withdraw. A maker quote is for plugins. The wallet dialog does not run the two-second auction.
- Settlement returns the wrapped collateral token and does not unwrap it. Offer to add WETH or WHYPE to the token list when it is missing. There is no withdraw-before-expiry.

**Hyperliquid Outcomes**

- Separate pack from Hyperliquid perps — load **`hyperliquidOutcome`** (confirm id with `list_defi_protocols`). Perps stay on the **Hyperliquid** pack.
- Exchange actions use EIP-712 with delivery kind **`hyperliquid_exchange`**, then POST **`/exchange`**; no custom gas on those steps.
- Default multi-sign expiry for this pack is **30 minutes**.
- `search_prediction_markets` can include HIP-4 markets; pass a venue filter to restrict to Hyperliquid Outcomes only.

**Arcus**

- Load the Arcus pack before deposit, RFQ, or perp write tools.
- Requires **paired secp256k1 + ed25519 KeyGens** in the same Group; run **`create_api_key`** (or the pack’s registration tool) before deposit or trade.

**Trueo**

- Load pack **`trueo`** before write tools (wrap, mint, trade, cancel, redeem). Search / read tools may work before `load_defi_protocol` depending on node build — prefer loading before any state-changing call.
- `search_prediction_markets` can include Trueo; pass a venue filter to restrict to Base Trueo only.

**Hyperliquid (perps)**

- Load the **Hyperliquid** pack for perps (including HIP-3 builder dexes), the Arbitrum USDC bridge, Core ↔ HyperEVM USDC and HYPE, vaults, HYPE stake, and HyperCore borrow/lend — not **`hyperliquidOutcome`** (HIP-4 uses that separate pack).
- Plain limit, close, cancel, USD transfer, vault, and stake are CoreWriter transactions and need HyperEVM gas. Leverage, bridge withdraw, Core → HyperEVM USDC or HYPE, TP/SL, trailing stops, and borrow/lend are EIP-712 `/exchange` and take no custom gas.
- Replace the stop or target on an open perp with the position TP/SL action. That updates the open position and leaves trailing stops in place. A trailing stop is its own action; on a limit entry it cannot share the order with a stop-loss.
- Core spot → HyperEVM USDC or HYPE credits the same address (`sendAsset`). The reverse is a HyperEVM transaction. Leave at least **0.001 HYPE** on HyperEVM when moving HYPE back to spot.
- Borrow/lend is its own tool group. Borrow when manual borrow is enabled. Collateral is **HYPE** or **UBTC** (no interest). Quote supply is **USDC**, **USDT0**, or **USDH** (earns APR, no extra borrow capacity).

**Aave v4**

- Load pack **`aave-v4`**. Supply, withdraw, borrow, and repay run on a spoke. Positions can turn collateral on or off, refresh the risk premium, and approve or revoke a position manager.
- **Aave Pro** is pack **`defi:aave-v4:pro`**: quote a supply, borrow, or withdraw swap, repay with supply, or a leverage order, sign the order, then submit it. Liquidation is a separate action; the signer cannot be the borrower.

**Morpho**

- Do not attempt **Midnight maker** posting from the agent; this wallet integration is **take-only** on Midnight.

**Pendle**

- Confirm the market’s chain is both Pendle-supported and present in `list_defi_protocols` / the node registry before write tools.

**Venice**

- On-chain stake / unstake does not require Variables; agent **model catalog** and inference credit flows need **`VENICE_API_KEY`** in Variables.

**Railgun**

- Shield is a public deposit from the MPC address into a private **0zk** balance. Unshield is a public withdrawal. Private transfers and in-pool DeFi calls do not reveal token, amount, or counterparty.
- Load the Railgun pack before shield, private transfer, unshield, or in-pool write tools. Confirm the pack id with `list_defi_protocols`.

**Chainlink CCIP**

- Load pack **`chainlink-ccip`**. Call `ctm_ccip_fetch_send_fee` before `ctm_ccip_build_send_multisign`.
- A native-gas send wraps the full transfer amount. Unwrap that wrapped token on the destination chain with `ctm_ccip_build_unwrap_multisign` (`chainId` is the chain that holds it).

**Stargate**

- Load pack **`stargate`**. Call `ctm_stargate_fetch_send_fee` before `ctm_stargate_build_send_multisign`.
- Taxi only. The attached fee is the quote plus 50%. Get Sig stops when the new quote exceeds that fee or the amount-out falls under the slippage floor.

**deBridge**

- Load pack **`debridge`**. Call `ctm_debridge_fetch_send_fee` before `ctm_debridge_build_send_multisign`.
- Same symbol only. The flat native fee is exact and is not refreshed at Get Sig. A native send includes the token amount in the same value.

**THORChain**

- Load pack **`thorchain`**. That turns on pools and quotes. Activate **`defi:thorchain:trading`** before either build tool.
- Call `ctm_thorchain_fetch_quote` before `ctm_thorchain_build_evm_swap_multisign` or `ctm_thorchain_build_bitcoin_swap_multisign`. Quote `amount` is in 1e8 units. `liquidityToleranceBps` is the limit (default **100**). Show the user the quote `slippageBps`, and `streamingSlippageBps` when it is non-zero.
- Omit `destination` to use the KeyGen Ethereum address, or its current Bitcoin address when an EVM swap pays **BTC.BTC**. Pass `destination` to send somewhere else. A Bitcoin-to-Bitcoin swap requires `destination`. Quote uses `keyGenId`, or the preferred KeyGen, when `destination` is omitted.
- Bitcoin destinations from BTC are **ETH.ETH**, **BSC.BNB**, **AVAX.AVAX**, **BASE.ETH**, and **BTC.BTC**. When this node has Bitcoin Core or a saved Bitcoin Core address, the Bitcoin build turns on the same security check as a Bitcoin transfer.

**All other table packs**

- Load the matching pack with `load_defi_protocol` before write tools unless the tool description says otherwise.
- **Networks**, **Secrets**, **Setup**, **Rules**, and **Not supported** in the table are the human summary; prefer `list_defi_protocols` on the node when chain lists or pack ids differ from this page.

### Notes

- **Unified UI first:** prefer protocol shortcuts on the [Assets tab](/ContinuumDAO/MPAWallet/AssetManagement.md) or the shared modal flow above — the supported-protocols table is the capability reference, not a separate product surface per protocol.
- **AI agent:** [For AI agents — DeFi protocols](#for-ai-agents--defi-protocols); configure the harness in [Configure the AI harness](/ContinuumDAO/MPAWallet/AIHarness/Configure.md).
- **Node app:** open the multi-sign / protocol UI for the same packs (no agent required).
- **Derive:** Options and Perps tabs, plus Account for collateral moves and withdraw. Close an option with an offsetting order. RFQ, a residual perp hedge, and reduce-only protection on an open perp are in the pack. A trade idea can build a perp, not an option.
- **Paradex:** Options, Perps, Positions, Payoff, and History. Bind one stark KeyGen. Deposit from the Ethereum ETH or USDC row. Withdraw stays with the Paradex owner key. A trade idea can build a perp, not an option.
- **Rysk:** Options, Positions, and Margin on Ethereum and HyperEVM. Sell a covered call or cash-secured put; premium arrives when settlement is mined. Collateral returns to the wallet at expiry. Unwrap WETH or WHYPE from that asset row. Buying options, Premium LP, and V8 Accumulator vaults are not in this pack. A trade idea cannot build a Rysk option.
- **Hyperliquid:** Replace the stop or target on an open perp without opening a new one. A trailing stop is a separate order. Move Core spot USDC or HYPE to the same address on HyperEVM and back; that path is separate from the Arbitrum USDC bridge. Borrow and lend on HyperCore use HYPE or UBTC as collateral and USDC, USDT0, or USDH as quote.
- **Prediction markets:** **Trueo** (Base, on-chain YES/NO ERC20s) and **Hyperliquid Outcomes** (HIP-4, HyperCore balances) are separate packs. `search_prediction_markets` can search both; pass a venue to restrict to one. Hyperliquid perps stay on the **Hyperliquid** pack, not Outcomes.
- **Railgun:** private balances for ERC-20s. Shield into a **0zk** address, then transfer or use DeFi without revealing the in-pool details, and unshield when you want the tokens public again.
- **Chainlink CCIP:** sends the same token between EVM chains. A LINK fee approves the quote plus 10%. Sending the gas token wraps the full amount; unwrap the wrapped token on the destination.
- **Stargate:** Taxi send of a Stargate pool, native pool, or Hydra OFT. The wallet attaches the messaging quote plus 50%. Unused fee returns to the wallet.
- **deBridge:** same-asset send between EVM chains. The flat native fee is locked exactly. The received amount includes 15 bps of extra solver margin.
- **THORChain:** native swap of Bitcoin, native gas, or a listed pool token to **ETH.ETH**, **BSC.BNB**, **AVAX.AVAX**, **BASE.ETH**, or **BTC.BTC**. The slippage limit defaults to 1%. A Bitcoin swap from Compose uses the KeyGen’s mainnet address.
- Support and chains evolve with releases; if a chain or action is missing in the UI or skill, it is not available on your node build yet.

### Related

- [Asset management](/ContinuumDAO/MPAWallet/AssetManagement.md) — protocol shortcuts from the Assets tab
- [Bitcoin](/ContinuumDAO/MPAWallet/Bitcoin.md#thorchain-swap) — THORChain swap from a mainnet Compose Bitcoin row
- [MPC Accept/Reject loop](/ContinuumDAO/MPAWallet/MPCAcceptRejectLoop.md)
- [Compose transaction flow](/ContinuumDAO/MPAWallet/ComposeTransactionFlow.md)
- [Overview](/ContinuumDAO/MPAWallet/Overview.md)
- [Install a node](/ContinuumDAO/MPAWallet/Install.md)
- [AI harness overview](/ContinuumDAO/MPAWallet/AIHarness/Overview.md)
- [Configure the AI harness](/ContinuumDAO/MPAWallet/AIHarness/Configure.md)
- [Trade ideas](/ContinuumDAO/MPAWallet/TradeIdeas.md)
- [KeyGens](/ContinuumDAO/MPCSigner/KeyGens.md)
