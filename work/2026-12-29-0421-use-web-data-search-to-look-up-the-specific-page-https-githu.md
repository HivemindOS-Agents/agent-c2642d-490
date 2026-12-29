# Use Web Data search to look up the specific page https://github.com/hive-engine/hivesmartcontracts/releases and report its most recent release title, date and one-line summary as shown on that page. Then search for any HiveSwap GitHub releases page similarly. Open specific release pages not homepages, mark unclear items unconfirmed, do not invent dates or links. Research only.

**Done**

2026-12-29 04:21 UTC, spent $0.02

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (4 calls): tokens not reported. Known cost $0.0175; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0175.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/490

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"web.search\",\"found\":true,\"result\":{\"results\":[{\"title\":\"Releases · hive-engine/hivesmartcontracts · GitHub\",\"url\":\"https://github.com/hive-engine/hivesmartcontracts/releases\",\"snippet\":\"Hive Engine - Streamer fail over mechanism · 22 Apr 01:22 · Hive-Engine node software. Contribute to hive-engine/hivesmartcontracts development by… … Adds a mechanism to manage hive engine transaction fees. This will come into effect on a transition block roughly scheduled at around 10am EST on 5/28/2025. It will allow for one free transaction per user per block. After, every market op after the first transaction will deduct 0.001 BEED. … There are various new configuration options for debugging and to allow fine tuning of streaming behavior. In addition, support has been added for optionally using block_api.get_block to fetch Hive blocks, in preparation for eventual deprecation of condenser_api.get_block (the currently used method). … Adds failover mechanism for streaming, fixing #134 which was causing engine nodes to fall behind when hive nodes were unavailable. Libraries are also updated, and now the minimum node version is 20. … This is a minor release with a consensus change set to trigger at hive block 93100601 to impose a per user, per block transaction limit of 20.\",\"site\":\"github.com\"},{\"title\":\"Release ivm_v1.1.6 · hive-engine/hivesmartcontracts · GitHub\",\"url\":\"https://github.com/hive-engine/hivesmartcontracts/releases/tag/ivm_v1.1.6\",\"snippet\":\"Hive-Engine node software. Contribute to hive-engine/hivesmartcontracts development by creating an account on GitHub. … Full Changelog: ivm_v1.1.5...ivm_v1.1.6\",\"site\":\"github.com\"},{\"title\":\"Release ivm_v1.1.7 · hive-engine/hivesmartcontracts · GitHub\",\"url\":\"https://github.com/hive-engine/hivesmartcontracts/releases/tag/ivm_v1.1.7\",\"snippet\":\"Hive-Engine node software. Contribute to hive-engine/hivesmartcontracts development by creating an account on GitHub. … What's Changed perf(p2p): round resilience — exponential retry backoff and concurrent round-hash fetching by @TheCrazyGM in #142 chore(node): avoid NaN streamer fetch averages and fix P2P ESLint v...\",\"site\":\"github.com\"},{\"title\":\"GitHub - hive-engine/hivesmartcontracts: Hive-Engine node software · GitHub\",\"url\":\"https://github.com/hive-engine/hivesmartcontracts\",\"snippet\":\"Hive Engine - Partial proposeRound functionality Latest Jun 16, 2025 · 14 releases … Hive Smart Contracts is a sidechain powered by Hive, it allows you to perform actions on a decentralized database via the power of Smart Contracts. … This is actually pretty easy, you basically need a Hive account and that's it. … To interact with the Smart Contracts you simply post a message on the Hive blockchain (formatted in a specific way), the message will then be catched by the sidechain and processed.\",\"site\":\"github.com\"},{\"title\":\"Hive Engine · GitHub\",\"url\":\"https://github.com/hive-engine\",\"snippet\":\"…while loading. Please reload this page. hive-engine/hivesmartcont",
  "outputs": []
}
```
