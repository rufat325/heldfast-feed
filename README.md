# MCP server tool changes

Last change observed 2026-12-06T23:01:27+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

167303 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 160966 readings of hosted servers that found their tools changed; 5950 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

Licence: this project's own data (measurements, dates, grades, counts, digests, checkpoints) is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The tool definitions recorded here are the servers' own text and remain their authors'; to ask for something to be removed, open an issue.

Subscribe: [feed.xml](feed.xml) (Atom) or [feed.json](feed.json). Every event, with the words that moved: [events/](events).

Each day's commit is anchored in Bitcoin with OpenTimestamps and signed with Sigstore: [checkpoints/](checkpoints). To check a day, rebuild the manifest of the commit it names, compare it with `manifest_sha256`, then verify the proof (the full steps, and what each one trusts, are in [TRANSPARENCY.md](https://github.com/rufat325/heldfast/blob/main/docs/TRANSPARENCY.md#checkpoints)):

```bash
day=2026-09-28
commit=$(python3 -c "import json; print(json.load(open('checkpoints/$day.json'))['feed_commit'])")
mkdir ../at && git -c core.autocrlf=false archive "$commit" | tar -x -C ../at
(cd ../at && find . -type f ! -path './checkpoints/*' -printf '%P\0' \
  | LC_ALL=C sort -z | xargs -0 sha256sum | sha256sum)   # = manifest_sha256
pip install opentimestamps-client && ots verify checkpoints/$day.json.ots
```

`quiet`: a graded pin forwards every changed tool (new tools still need approval). `review`: a change introduced an agent-directed instruction, hidden character, credential path or look-alike letter, or, from 2026-09-27, a price the previous version did not state. Events before that date were graded without prices and are kept as they were graded. Review means read it, not that it is hostile.

| published | server | release | tools | grade |
|---|---|---|---|---|
| 2026-12-06 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-05T173456429483 -> 2026-12-06T230129663371 | 6 changed (every tool) | quiet |
| 2026-12-06 | `remote/io.github.andzar22/offstereo` | 2026-12-06T140235565742 -> 2026-12-06T230126682431 | 1 changed | quiet |
| 2026-12-06 | `remote/xyz.urbangametheory/urban-game-theory` | 2026-12-06T015818162324 -> 2026-12-06T230122235393 | 2 changed | quiet |
| 2026-12-06 | `remote/com.tickmarkbooks/mcp` | 2026-12-06T140227854831 -> 2026-12-06T230119279456 | 4 changed | quiet |
| 2026-12-06 | `remote/com.stunlist/stunlist` | 2026-12-05T173438501244 -> 2026-12-06T230114996781 | 1 added | review |
| 2026-12-06 | `remote/com.idosgames/platform` | 2026-12-06T140222732476 -> 2026-12-06T230114619884 | 1 changed | quiet |
| 2026-12-06 | `remote/com.caelaralabs/seo` | 2026-12-04T140320405746 -> 2026-12-06T230111897848 | 18 changed, 35 removed (every tool) | quiet |
| 2026-12-06 | `remote/pl.finwire/data` | 2026-12-04T233741617823 -> 2026-12-06T230108020237 | 2 changed, 3 added | quiet |
| 2026-12-06 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-05T173432460874 -> 2026-12-06T230107430516 | 2 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-06T140216775053 -> 2026-12-06T230105450927 | 1 changed | quiet |
| 2026-12-06 | `remote/com.professorotter/activities` | 2026-12-06T140217672021 -> 2026-12-06T230106106388 | 45 changed (every tool) | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-06T140216358521 -> 2026-12-06T230104952943 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-06T140216217241 -> 2026-12-06T230105198563 | 1 changed | quiet |
| 2026-12-06 | `remote/com.phantompipe/phantom-pipe` | 2026-12-06T015805205760 -> 2026-12-06T230104070030 | 5 changed | review |
| 2026-12-06 | `remote/io.outil/outil` | 2026-12-05T173427736133 -> 2026-12-06T230103038646 | 8 changed, 1 added | quiet |
| 2026-12-06 | `remote/network.moonbeam.next/api-onesource-io` | 2026-12-06T140214590147 -> 2026-12-06T230059867420 | 1 added, 1 removed | quiet |
| 2026-12-06 | `remote/io.github.GeminiGeorge22/fmf-walletintel` | 2026-12-04T013620623656 -> 2026-12-06T230058522996 | 3 changed | quiet |
| 2026-12-06 | `remote/dev.uptimepage/uptimepage` | 2026-12-04T113711370044 -> 2026-12-06T230057128581 | 5 changed | quiet |
| 2026-12-06 | `remote/io.github.corsur/swarm-tips` | 2026-12-06T140211280331 -> 2026-12-06T230055186368 | 3 changed | quiet |
| 2026-12-06 | `remote/com.rivalsweeper/signals` | 2026-12-04T113635912598 -> 2026-12-06T230054381634 | 1 added | quiet |
| 2026-12-06 | `remote/pl.qualityisland/mcp` | 2026-12-06T140210014306 -> 2026-12-06T230054816120 | 7 changed (every tool) | quiet |
| 2026-12-06 | `remote/swiss.openhelvetia/gateway` | 2026-12-06T140208511742 -> 2026-12-06T230052984157 | 13 changed | quiet |
| 2026-12-06 | `remote/io.kompare/search` | 2026-12-06T140208392477 -> 2026-12-06T230052242292 | 2 changed | quiet |
| 2026-12-06 | `remote/dev.kitscout/kitscout` | 2026-12-06T140205707447 -> 2026-12-06T230050693887 | 1 changed | quiet |
| 2026-12-06 | `remote/com.dilutionscan/mcp` | 2026-12-05T173413429485 -> 2026-12-06T230050129129 | 2 changed | quiet |
| 2026-12-06 | `remote/io.github.torsviklabs/contraptify` | 2026-12-05T083402015238 -> 2026-12-06T230048698443 | 4 changed | quiet |
| 2026-12-06 | `remote/io.github.qxxx5vyd77-byte/directors-lookbook` | 2026-12-06T140201364746 -> 2026-12-06T230045548349 | 1 changed | quiet |
| 2026-12-06 | `remote/ai.instabids/instabids` | 2026-12-06T140157459582 -> 2026-12-06T230042504297 | 1 changed | quiet |
| 2026-12-06 | `remote/com.scriptmasterlabs/hive402` | 2026-12-06T140155771123 -> 2026-12-06T230040953806 | 17 changed (every tool) | quiet |
| 2026-12-06 | `remote/com.ksaworks/goldcoach` | 2026-12-05T173400100307 -> 2026-12-06T230040529003 | 1 changed | quiet |
| 2026-12-06 | `remote/org.litote/errance` | 2026-12-05T173355012675 -> 2026-12-06T230039242194 | 2 changed | quiet |
| 2026-12-06 | `remote/com.fillprompt/fillprompt` | 2026-12-04T233618788448 -> 2026-12-06T230038092835 | 1 changed | quiet |
| 2026-12-06 | `remote/com.eshopmcp/eshopmcp` | 2026-12-04T013523941718 -> 2026-12-06T230038301665 | 2 changed | quiet |
| 2026-12-06 | `remote/com.dispatchmath/mcp` | 2026-12-06T140139275689 -> 2026-12-06T230037418777 | 4 changed | quiet |
| 2026-12-06 | `remote/com.caelaralabs/crypto` | 2026-12-04T140113668926 -> 2026-12-06T230035381458 | 20 changed, 35 removed (every tool) | quiet |
| 2026-12-06 | `remote/com.caelaralabs/compliance` | 2026-12-04T140111062787 -> 2026-12-06T230034361421 | 18 changed, 35 removed (every tool) | quiet |
| 2026-12-06 | `remote/com.wellnessa-i/mcp` | 2026-12-04T013545825758 -> 2026-12-06T230034230003 | 1 changed | quiet |
| 2026-12-06 | `remote/com.thewellnesslondon/mcp` | 2026-12-06T140206184588 -> 2026-12-06T230033020050 | 1 changed | quiet |
| 2026-12-06 | `remote/com.synthexforge.x402/paid-agent-services` | 2026-12-04T233913362068 -> 2026-12-06T230034484215 | 2 changed | quiet |
| 2026-12-06 | `remote/com.citedindex/mcp` | 2026-12-06T140130661918 -> 2026-12-06T230034625994 | 4 changed | quiet |
| 2026-12-06 | `remote/io.github.wyroapi/wyro.1` | 2026-12-04T233807870714 -> 2026-12-06T230031977361 | 1 added | quiet |
| 2026-12-06 | `remote/io.github.sorzio/sorzio` | 2026-12-06T015744944930 -> 2026-12-06T230033733747 | 7 changed | quiet |
| 2026-12-06 | `remote/studio.gradients/mcp` | 2026-12-06T140204322964 -> 2026-12-06T230031512864 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.Houski/property-data` | 2026-12-04T114843991736 -> 2026-12-06T230028977871 | 1 changed | quiet |
| 2026-12-06 | `remote/io.bodywise/mcp` | 2026-12-06T015740262956 -> 2026-12-06T230033964879 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-05T173408454030 -> 2026-12-06T230026844184 | 1 changed | quiet |
| 2026-12-06 | `remote/com.visdenda/public` | 2026-12-05T173410613832 -> 2026-12-06T230028964558 | 3 changed | quiet |
| 2026-12-06 | `remote/com.auditnewportnews/public-archive` | 2026-12-04T013554069135 -> 2026-12-06T230027165821 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.8bitbudgets.uk-drops-feed/uk-drops-feed` | 2026-12-04T233845398130 -> 2026-12-06T230025644258 | 1 changed | quiet |
| 2026-12-06 | `remote/com.theagentsindex/mcp` | 2026-12-06T140157553998 -> 2026-12-06T230024710041 | 4 changed | quiet |
| 2026-12-06 | `remote/com.biggervs/biggervs` | 2026-12-06T015729197150 -> 2026-12-06T230027653353 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-06T015738028942 -> 2026-12-06T230023736821 | 1 changed | quiet |
| 2026-12-06 | `remote/com.trackerhacker/mcp` | 2026-12-06T140127511988 -> 2026-12-06T230021288389 | 3 changed | quiet |
| 2026-12-06 | `remote/com.avanciq/toolpulse` | 2026-12-04T233742041448 -> 2026-12-06T230020903277 | 3 added | quiet |
| 2026-12-06 | `remote/io.zsign/zsign.1` | 2026-12-04T114337198020 -> 2026-12-06T230021129955 | 1 changed | quiet |
| 2026-12-06 | `remote/com.ticketfairy/ticket-fairy-public-events` | 2026-12-04T233846132362 -> 2026-12-06T230019418585 | 1 changed | quiet |
| 2026-12-06 | `remote/co.barmaan/barmaan` | 2026-12-04T013420847570 -> 2026-12-06T230026073058 | 2 changed | quiet |
| 2026-12-06 | `remote/io.github.rccola990-cloud/x402-agent-store` | 2026-12-06T140124977861 -> 2026-12-06T230018443631 | 1 added | quiet |
| 2026-12-06 | `remote/io.github.orphik/specprism` | 2026-12-06T140152495240 -> 2026-12-06T230017742269 | 1 changed | quiet |
| 2026-12-06 | `remote/com.soundprove/voice-bank` | 2026-12-04T233835514671 -> 2026-12-06T230019950681 | 2 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 112573 substantive, 53396 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 402 | 340 | 62 | 0 |
| `hermoso.ai` | 328 | 327 | 1 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| 13088 other operators | 64750 | 60625 | 3992 | 133 |
