# MCP server tool changes

Last change observed 2026-11-29T13:07:28+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

151621 changes to a tool definition: 5850 npm releases (5604 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 145771 readings of hosted servers that found their tools changed; 5357 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-29 | `remote/com.zap-hosting/zapx` | 2026-11-27T091013040284 -> 2026-11-29T130730032230 | 1 added | quiet |
| 2026-11-29 | `remote/xyz.quantumatlas/x402-payment-hub` | 2026-11-28T150239388756 -> 2026-11-29T130724803200 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.liad142/yedapo` | 2026-11-29T014339418098 -> 2026-11-29T130720781335 | 2 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.github.sudzikcoin/suverse-agent-assistant` | 2026-11-28T083144349361 -> 2026-11-29T130712106824 | 3 changed | quiet |
| 2026-11-29 | `remote/no.restplass/travel-search` | 2026-11-29T014336605682 -> 2026-11-29T130700981489 | 2 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.ocolo.www/project-requests` | 2026-11-18T135836660829 -> 2026-11-29T130653744762 | 1 changed | quiet |
| 2026-11-29 | `remote/gg.keyfinder/price-lookup` | 2026-11-24T165742955569 -> 2026-11-29T130642349394 | 1 changed | quiet |
| 2026-11-29 | `remote/com.juzpost/mcp` | 2026-11-21T215731320105 -> 2026-11-29T130641331054 | 2 changed, 3 removed | quiet |
| 2026-11-29 | `remote/com.yedabase/yedabase` | 2026-11-19T162331145559 -> 2026-11-29T130610282281 | 5 changed | quiet |
| 2026-11-29 | `remote/com.yangopen/mcp` | 2026-11-26T173001430107 -> 2026-11-29T130609419409 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.XGamesFun/solana-kit` | 2026-11-24T170304242917 -> 2026-11-29T130610604000 | 8 changed | quiet |
| 2026-11-29 | `remote/dk.afbudsrejser/travel-search` | 2026-11-29T014334531729 -> 2026-11-29T130604026446 | 2 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.86hc/hongkong-company` | 2026-11-15T142526840863 -> 2026-11-29T130603146791 | 9 changed, 3 added (every tool) | review |
| 2026-11-29 | `remote/app.wieldr/radar` | 2026-11-23T185352695414 -> 2026-11-29T130553943354 | 15 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.taifoon/coordination-layer.1` | 2026-11-29T014345376302 -> 2026-11-29T130548766109 | 1 changed | review |
| 2026-11-29 | `remote/io.suverse.www/catalog` | 2026-11-28T083243425278 -> 2026-11-29T130547736524 | 3 changed | quiet |
| 2026-11-29 | `remote/io.github.eamwhite1/agent-trust` | 2026-11-22T104707392048 -> 2026-11-29T130546340149 | 1 changed | quiet |
| 2026-11-29 | `remote/se.sistaminuten/travel-search` | 2026-11-29T014344722588 -> 2026-11-29T130542233577 | 2 changed (every tool) | quiet |
| 2026-11-29 | `remote/jp.wariwari/wariwari` | 2026-11-29T014333414320 -> 2026-11-29T130539763561 | 41 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.github.Fizzl13/x402-doctor` | 2026-11-24T165618710166 -> 2026-11-29T130540769174 | 2 changed, 3 added | quiet |
| 2026-11-29 | `remote/com.visdenda/free` | 2026-11-28T160443817174 -> 2026-11-29T130532440195 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.fenrici1/periodfinder` | 2026-09-23T161032209739 -> 2026-11-29T130529745052 | 1 changed | quiet |
| 2026-11-29 | `remote/com.vidreno/mcp` | 2026-11-27T171401780556 -> 2026-11-29T130528458766 | 1 changed, 4 added | quiet |
| 2026-11-29 | `remote/io.github.ohad6k/viberaven-guides` | 2026-11-29T014332916678 -> 2026-11-29T130527816339 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.andzar22/offstereo` | 2026-11-23T081921746827 -> 2026-11-29T130526077017 | 5 changed, 4 added | quiet |
| 2026-11-29 | `remote/io.github.homeaccount7/signaldock` | 2026-11-28T150404930044 -> 2026-11-29T130523259581 | 1 changed | quiet |
| 2026-11-29 | `remote/com.metaltakip/digest` | 2026-11-23T185809291167 -> 2026-11-29T130521385760 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.girapphe/memostem` | 2026-11-27T145118535946 -> 2026-11-29T130523632590 | 2 changed, 1 added | quiet |
| 2026-11-29 | `remote/com.kondevs/content-hub` | 2026-11-19T162229496464 -> 2026-11-29T130516469470 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.cyanheads/us-lobbying-mcp-server` | 2026-11-16T122814199223 -> 2026-11-29T130515755306 | 3 changed | quiet |
| 2026-11-29 | `remote/com.kaicalls/kaicalls` | 2026-11-27T145111142771 -> 2026-11-29T130514460500 | 1 changed | quiet |
| 2026-11-29 | `remote/com.multilo/multilo` | 2026-09-23T160846444528 -> 2026-11-29T130508496179 | 3 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.trylode/lode` | 2026-11-29T014332445193 -> 2026-11-29T130459292277 | 6 changed, 1 added | quiet |
| 2026-11-29 | `remote/io.github.SusanAcharya/design-lounge` | 2026-11-15T115600128255 -> 2026-11-29T130459002998 | 1 added | quiet |
| 2026-11-29 | `remote/app.designmdpro/designmdpro` | 2026-11-25T105904735601 -> 2026-11-29T130458564498 | 2 changed, 1 added | quiet |
| 2026-11-29 | `remote/fun.trnch/trnch` | 2026-11-25T174556801048 -> 2026-11-29T130456403897 | 1 changed | quiet |
| 2026-11-29 | `remote/com.cookiefreeanalytics/mcp` | 2026-11-28T145940824342 -> 2026-11-29T130456577276 | 17 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.trendtemplate/templates` | 2026-11-28T145959986910 -> 2026-11-29T130454301608 | 2 changed | quiet |
| 2026-11-29 | `remote/io.github.TMcodingarc/bull-otc` | 2026-11-28T160238230847 -> 2026-11-29T130452758732 | 6 changed | quiet |
| 2026-11-29 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-11-29T014318607770 -> 2026-11-29T130447124591 | 2 changed | quiet |
| 2026-11-29 | `remote/no.apier/mcp` | 2026-11-25T175002011788 -> 2026-11-29T130444530558 | 1 added | quiet |
| 2026-11-29 | `remote/es.argohub.www/fulfillment-ecommerce` | 2026-11-16T163154427752 -> 2026-11-29T130443361739 | 1 changed | quiet |
| 2026-11-29 | `remote/net.tipmaster/consensus` | 2026-10-29T104443022802 -> 2026-11-29T130439104760 | 6 changed | quiet |
| 2026-11-29 | `remote/io.github.dwiel/buyusbcables` | 2026-11-25T175137943785 -> 2026-11-29T130429499034 | 3 changed | quiet |
| 2026-11-29 | `remote/com.wintraits/wintraits` | 2026-11-22T104603033433 -> 2026-11-29T130428081093 | 1 changed, 1 added | quiet |
| 2026-11-29 | `remote/io.github.dimabalony/whentofly` | 2026-11-28T083241074537 -> 2026-11-29T130425713732 | 1 changed | quiet |
| 2026-11-29 | `remote/tools.systra/systra-tools` | 2026-11-23T185157913012 -> 2026-11-29T130406451302 | 1 changed | quiet |
| 2026-11-29 | `remote/tech.dc5.whois/dc5-whois` | 2026-11-14T140055103248 -> 2026-11-29T130403538048 | 5 changed | quiet |
| 2026-11-29 | `remote/io.github.MSNR-Create/symbiosis-agora` | 2026-11-26T172839800325 -> 2026-11-29T130403047329 | 16 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.vet402/vet402` | 2026-11-25T105759492859 -> 2026-11-29T130358216934 | 1 changed | quiet |
| 2026-11-29 | `remote/no.verako/verako` | 2026-11-29T014340859320 -> 2026-11-29T130355477792 | 2 changed | quiet |
| 2026-11-29 | `remote/com.luxurylodgingpm.stay/luxury-lodging` | 2026-11-23T185134031335 -> 2026-11-29T130343253839 | 1 changed | quiet |
| 2026-11-29 | `remote/io.suverse.versum/catalog` | 2026-11-28T083157167765 -> 2026-11-29T130337082254 | 3 changed | quiet |
| 2026-11-29 | `remote/io.github.spree/ecommerce-docs` | 2026-11-28T145844952808 -> 2026-11-29T130335697790 | 1 changed | quiet |
| 2026-11-29 | `remote/com.tryrankwise/rankwise` | 2026-11-22T104457436085 -> 2026-11-29T130331605996 | 2 changed | quiet |
| 2026-11-29 | `remote/at.space-core/game` | 2026-11-19T135847646519 -> 2026-11-29T130332333675 | 5 changed | quiet |
| 2026-11-29 | `remote/com.tradermarketcap/prices` | 2026-11-28T145801971872 -> 2026-11-29T130323578310 | 7 changed, 3 added | quiet |
| 2026-11-29 | `remote/uk.co.tpsclear/tpsclear` | 2026-11-03T122650511857 -> 2026-11-29T130322511018 | 1 changed | quiet |
| 2026-11-29 | `remote/dev.pages.smithtalks/smithtalks` | 2026-10-18T113223800838 -> 2026-11-29T130321114008 | 2 changed | quiet |
| 2026-11-29 | `remote/io.github.cyanheads/uk-parliament-mcp-server` | 2026-11-16T122745377048 -> 2026-11-29T130318449400 | 10 changed, 1 added (every tool) | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 101173 substantive, 49168 that changed only numbers (a catalogue counter ticking, a date), 1280 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 84220 | 38424 | 45796 | 0 |
| `a2awire.com` | 4507 | 4507 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 575 | 575 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 403 | 403 | 0 | 0 |
| `revmesh2074.workers.dev` | 384 | 324 | 60 | 0 |
| `sistaminuten.se` | 298 | 8 | 0 | 290 |
| `afbudsrejser.dk` | 297 | 8 | 0 | 289 |
| `akkilahdot.fi` | 297 | 7 | 0 | 290 |
| `restplass.no` | 297 | 8 | 0 | 289 |
| `socialloop.ai` | 287 | 287 | 0 | 0 |
| 12090 other operators | 57147 | 53713 | 3312 | 122 |
