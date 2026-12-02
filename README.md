# MCP server tool changes

Last change observed 2026-12-02T03:32:29+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

158450 changes to a tool definition: 6096 npm releases (5850 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 152354 readings of hosted servers that found their tools changed; 5551 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-02 | `remote/xyz.quantumatlas/x402-payment-hub` | 2026-11-29T225700787787 -> 2026-12-02T033229921853 | 16 changed (every tool) | quiet |
| 2026-12-02 | `remote/io.github.wyattpalm2-eng/x402-seller` | 2026-11-24T165831550788 -> 2026-12-02T033227671215 | 1 changed, 9 added, 8 removed | review |
| 2026-12-02 | `remote/io.github.huntercarver24/signal-desk` | 2026-11-02T163638745933 -> 2026-12-02T033226634157 | 2 changed, 3 added | quiet |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/x402-bazaar-rank` | 2026-11-19T135908642618 -> 2026-12-02T033227158204 | 9 changed, 17 added | review |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/evm-wallet-onchain` | 2026-11-13T120040347513 -> 2026-12-02T033225336231 | 3 added | review |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/cve-package-domain-security` | 2026-11-23T185521344900 -> 2026-12-02T033225235100 | 6 added | review |
| 2026-12-02 | `remote/io.github.liad142/yedapo` | 2026-12-01T031619099746 -> 2026-12-02T033222338099 | 2 changed (every tool) | quiet |
| 2026-12-02 | `remote/com.tabflows/site` | 2026-11-17T135655499598 -> 2026-12-02T033201597694 | 1 changed | quiet |
| 2026-12-02 | `remote/com.starcovery/mcp` | 2026-12-01T031618607315 -> 2026-12-02T033154005405 | 77 changed (every tool) | quiet |
| 2026-12-02 | `remote/no.restplass/travel-search` | 2026-12-01T031618245060 -> 2026-12-02T033138328543 | 1 changed | quiet |
| 2026-12-02 | `remote/pl.podziemieanalityczne/dane` | 2026-11-30T150224402735 -> 2026-12-02T033123075176 | 2 changed | quiet |
| 2026-12-02 | `remote/io.github.openaccountants/openaccountants` | 2026-11-23T185451135885 -> 2026-12-02T033118552553 | 2 changed | quiet |
| 2026-12-02 | `remote/dev.zambo/zambo` | 2026-11-21T215718190227 -> 2026-12-02T033107855984 | 37 changed, 2 added (every tool) | review |
| 2026-12-02 | `remote/io.github.eamwhite1/agent-trust` | 2026-12-01T031627432709 -> 2026-12-02T033102331688 | 1 changed | quiet |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/sec-filings-tenders` | 2026-11-18T135933340926 -> 2026-12-02T033054916880 | 4 added | review |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/fx-rates-news-weather-data` | 2026-11-30T150244349402 -> 2026-12-02T033054801138 | 7 added | review |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/agent-memory-utils` | 2026-11-13T120028527745 -> 2026-12-02T033055385658 | 1 changed | quiet |
| 2026-12-02 | `remote/com.iscabox/iscabox` | 2026-11-23T185436265835 -> 2026-12-02T033052086703 | 1 changed | quiet |
| 2026-12-02 | `remote/app.voxball/verdicts` | 2026-11-16T163400986630 -> 2026-12-02T033049009313 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.Hyatus-Living/hyatus-stays` | 2026-11-27T214229985149 -> 2026-12-02T033106521293 | 1 changed, 2 added | quiet |
| 2026-12-02 | `remote/io.github.cryptoduke01/gloam` | 2026-11-27T145153468072 -> 2026-12-02T033041225044 | 1 changed | quiet |
| 2026-12-02 | `remote/cn.tandiu/data` | 2026-11-30T150232690565 -> 2026-12-02T033042288629 | 1 changed | quiet |
| 2026-12-02 | `remote/com.supersetapp/public` | 2026-11-27T145417257594 -> 2026-12-02T033039148335 | 1 changed, 1 added | quiet |
| 2026-12-02 | `remote/ai.frontierdesk/desk` | 2026-11-24T165730196454 -> 2026-12-02T033055089442 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.renderedfits/open-data` | 2026-11-26T172931631079 -> 2026-12-02T033028888295 | 2 added | quiet |
| 2026-12-02 | `remote/io.github.CodePhantom-1/ddmarketer-mcp` | 2026-11-22T104334751699 -> 2026-12-02T033023516931 | 2 changed | quiet |
| 2026-12-02 | `remote/io.deeplead/deeplead` | 2026-11-30T150117219713 -> 2026-12-02T033024033000 | 3 changed | quiet |
| 2026-12-02 | `remote/nl.prijsprofeet/prijsprofeet-be` | 2026-11-25T175231974669 -> 2026-12-02T033024060610 | 4 changed (every tool) | quiet |
| 2026-12-02 | `remote/nl.prijsprofeet/prijsprofeet` | 2026-11-25T175232310744 -> 2026-12-02T033023679719 | 4 changed (every tool) | quiet |
| 2026-12-02 | `remote/ai.context-link/context-link` | 2026-09-23T163132493163 -> 2026-12-02T033021802746 | 4 changed, 1 added (every tool) | quiet |
| 2026-12-02 | `remote/com.complianceautomator/public-mcp` | 2026-11-26T134654668103 -> 2026-12-02T033021339876 | 9 changed, 2 added (every tool) | quiet |
| 2026-12-02 | `remote/de.objelio/immobiliensuche` | 2026-11-21T151211154878 -> 2026-12-02T033018089911 | 2 changed | quiet |
| 2026-12-02 | `remote/domains.cheapest/cheapest-domains` | 2026-11-09T191538612614 -> 2026-12-02T033015271277 | 7 changed | quiet |
| 2026-12-02 | `remote/com.breadboardhub/circuits` | 2026-12-01T031616528505 -> 2026-12-02T033010789853 | 1 changed | quiet |
| 2026-12-02 | `remote/io.linkjolt/linkjolt` | 2026-11-30T150158623821 -> 2026-12-02T033005541992 | 1 changed | quiet |
| 2026-12-02 | `remote/com.kurdishtts/kurdish-tts-stt` | 2026-09-23T160845434400 -> 2026-12-02T033004854739 | 5 changed | quiet |
| 2026-12-02 | `remote/ae.beachclubs/mcp` | 2026-11-05T115650852456 -> 2026-12-02T033005325782 | 3 changed | quiet |
| 2026-12-02 | `remote/io.github.JcJamet/ia-qa-data` | 2026-11-30T150150018903 -> 2026-12-02T032955878605 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.omercebeci/hesapnokta` | 2026-11-16T163312926934 -> 2026-12-02T032955460339 | 10 changed | quiet |
| 2026-12-02 | `remote/dk.afbudsrejser/travel-search` | 2026-12-01T031617000576 -> 2026-12-02T032953195211 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.christopherjjellison-maker/zorvu` | 2026-11-25T175147492455 -> 2026-12-02T032950933437 | 1 changed | quiet |
| 2026-12-02 | `remote/app.zolvaagent/zolva` | 2026-11-30T150651352385 -> 2026-12-02T032951651704 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.zodiacs-org/zodiacs` | 2026-11-29T225745303711 -> 2026-12-02T032949278883 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-01T031623019814 -> 2026-12-02T032949671672 | 2 changed | quiet |
| 2026-12-02 | `remote/com.withsilex/x402-mcp` | 2026-11-30T150050083512 -> 2026-12-02T032946163179 | 8 changed | review |
| 2026-12-02 | `remote/io.github.LouisLin0723/fatestar-ziwei` | 2026-11-16T163306541256 -> 2026-12-02T032945477041 | 3 changed | quiet |
| 2026-12-02 | `remote/com.wht-ai/wai` | 2026-11-15T002353085531 -> 2026-12-02T032941432322 | 3 added | quiet |
| 2026-12-02 | `remote/com.xaminat/xaminat` | 2026-11-29T014341793602 -> 2026-12-02T032937265553 | 1 changed, 2 added | quiet |
| 2026-12-02 | `remote/io.github.Dcroyalty/xrplhub` | 2026-10-17T055958023252 -> 2026-12-02T032932779460 | 2 changed, 1 added | review |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/sanctions-kyb-compliance` | 2026-11-18T140018392221 -> 2026-12-02T032934686898 | 1 changed, 4 added | review |
| 2026-12-02 | `remote/uk.co.whatproperty/calculators` | 2026-11-30T150625576435 -> 2026-12-02T032932379953 | 5 changed, 4 added (every tool) | quiet |
| 2026-12-02 | `remote/com.wellnessa-i/mcp` | 2026-11-23T185604182690 -> 2026-12-02T032932062962 | 2 changed, 2 added | quiet |
| 2026-12-02 | `remote/world.byway/mcp` | 2026-10-20T104336771753 -> 2026-12-02T032927393187 | 1 changed, 4 added | quiet |
| 2026-12-02 | `remote/ch.greenwave.wall-x/agent-relay` | 2026-10-19T212011836492 -> 2026-12-02T032928704963 | 3 changed | quiet |
| 2026-12-02 | `remote/com.stackerscan/stackerscan` | 2026-11-07T064025929043 -> 2026-12-02T032921587709 | 2 changed | quiet |
| 2026-12-02 | `remote/io.github.sorzio/sorzio` | 2026-11-24T050409256344 -> 2026-12-02T032918228119 | 10 changed | quiet |
| 2026-12-02 | `remote/io.github.ohad6k/viberaven-guides` | 2026-11-29T130527816339 -> 2026-12-02T032914909239 | 2 changed | quiet |
| 2026-12-02 | `remote/com.vidreno/mcp` | 2026-11-30T150017466342 -> 2026-12-02T032915431698 | 1 changed, 2 added | quiet |
| 2026-12-02 | `remote/com.vibecodepicks/vibecodepicks` | 2026-11-24T165618711406 -> 2026-12-02T032914030447 | 1 changed | quiet |
| 2026-12-02 | `remote/com.vesremont/store` | 2026-10-17T060407146755 -> 2026-12-02T032914953821 | 3 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 106078 substantive, 51064 that changed only numbers (a catalogue counter ticking, a date), 1308 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 87954 | 40473 | 47481 | 0 |
| `a2awire.com` | 4777 | 4777 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 585 | 585 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 406 | 406 | 0 | 0 |
| `revmesh2074.workers.dev` | 388 | 328 | 60 | 0 |
| `sistaminuten.se` | 305 | 8 | 0 | 297 |
| `afbudsrejser.dk` | 304 | 8 | 0 | 296 |
| `akkilahdot.fi` | 304 | 8 | 0 | 296 |
| `restplass.no` | 304 | 8 | 0 | 296 |
| `socialloop.ai` | 294 | 294 | 0 | 0 |
| 12420 other operators | 59920 | 56274 | 3523 | 123 |
