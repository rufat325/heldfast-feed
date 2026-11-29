# MCP server tool changes

Last change observed 2026-11-29T13:52:01+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

151661 changes to a tool definition: 5850 npm releases (5604 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 145811 readings of hosted servers that found their tools changed; 5358 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-29 | `remote/studio.gradients/mcp` | 2026-11-29T130151767879 -> 2026-11-29T135202509453 | 1 changed | quiet |
| 2026-11-29 | `remote/fi.akkilahdot/travel-search` | 2026-11-29T130128514559 -> 2026-11-29T135201152840 | 2 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-11-28T145945310430 -> 2026-11-29T135154923904 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-11-29T125931250646 -> 2026-11-29T135149978944 | 1 changed | quiet |
| 2026-11-29 | `remote/com.simplehouseplanner/floor-plans` | 2026-11-29T125900372911 -> 2026-11-29T135148798089 | 1 changed | quiet |
| 2026-11-29 | `remote/no.restplass/travel-search` | 2026-11-29T130700981489 -> 2026-11-29T135148129215 | 1 changed | quiet |
| 2026-11-29 | `remote/co.sailrides/sail` | 2026-11-29T125822941426 -> 2026-11-29T135147770860 | 4 changed | quiet |
| 2026-11-29 | `remote/dk.afbudsrejser/travel-search` | 2026-11-29T130604026446 -> 2026-11-29T135145385905 | 1 changed | quiet |
| 2026-11-29 | `remote/app.rarylib/rarylib` | 2026-11-29T014326365418 -> 2026-11-29T135205095142 | 5 added | quiet |
| 2026-11-29 | `remote/jp.wariwari/wariwari` | 2026-11-29T130539763561 -> 2026-11-29T135144023944 | 2 changed | quiet |
| 2026-11-29 | `remote/com.rabbitimport/rabbit` | 2026-11-28T145712281051 -> 2026-11-29T135144967715 | 1 changed | quiet |
| 2026-11-29 | `remote/gg.pixly/mcp` | 2026-11-29T014324161612 -> 2026-11-29T135144232423 | 4 changed, 2 added | quiet |
| 2026-11-29 | `remote/se.sistaminuten/travel-search` | 2026-11-29T130542233577 -> 2026-11-29T135136501427 | 1 changed | quiet |
| 2026-11-29 | `remote/uk.minia2a/minia2a-mcp-remote` | 2026-11-29T125609545552 -> 2026-11-29T135137069041 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.girapphe/memostem` | 2026-11-29T130523632590 -> 2026-11-29T135135392255 | 2 changed, 1 removed | quiet |
| 2026-11-29 | `remote/com.anchorterminal/anchor-terminal` | 2026-11-28T145927060304 -> 2026-11-29T135133307699 | 2 changed, 2 added | quiet |
| 2026-11-29 | `remote/io.github.openvancamp/openvan-travel` | 2026-11-29T125441487931 -> 2026-11-29T135130816100 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.cloakmaster/pact0` | 2026-11-28T145559638166 -> 2026-11-29T135129560624 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.1145-am/syracuse-mcp-server` | 2026-11-28T150041862354 -> 2026-11-29T135129293562 | 2 changed | quiet |
| 2026-11-29 | `remote/io.github.dstrausser83/db-collab-hub` | 2026-11-27T214155988790 -> 2026-11-29T135124166390 | 1 changed | quiet |
| 2026-11-29 | `remote/space.finquest/finquest` | 2026-11-29T125639835114 -> 2026-11-29T135115458769 | 1 added, 3 removed | quiet |
| 2026-11-29 | `remote/fr.ip73/ip73` | 2026-11-29T125108930152 -> 2026-11-29T135114745926 | 2 changed | quiet |
| 2026-11-29 | `remote/app.outcomet/mcp` | 2026-11-27T144406089438 -> 2026-11-29T135112198985 | 27 changed, 18 added | quiet |
| 2026-11-29 | `remote/com.battery-snap/batterysnap` | 2026-11-29T125551580727 -> 2026-11-29T135112092605 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.mdexa-ai/mdexa` | 2026-11-29T125607624828 -> 2026-11-29T135110765388 | 1 added | quiet |
| 2026-11-29 | `remote/io.github.PascalSun/agenticgeomate` | 2026-11-29T014300504179 -> 2026-11-29T135111400335 | 22 added | quiet |
| 2026-11-29 | `remote/app.vercel.fork-for-agents/fork` | 2026-11-29T124913280427 -> 2026-11-29T135108419393 | 1 changed | quiet |
| 2026-11-29 | `remote/app.launchfiles/launchfiles` | 2026-11-29T125422124088 -> 2026-11-29T135106782469 | 2 changed | quiet |
| 2026-11-29 | `remote/ai.dualsoft/aas` | 2026-11-27T165909260993 -> 2026-11-29T135106784765 | 3 changed | quiet |
| 2026-11-29 | `remote/markets.iamai/marketplace` | 2026-11-29T125337647130 -> 2026-11-29T135103656417 | 1 changed | review |
| 2026-11-29 | `remote/ai.instabids/instabids` | 2026-11-29T014315133443 -> 2026-11-29T135102450081 | 1 changed | quiet |
| 2026-11-29 | `remote/ai.callmcp/server` | 2026-11-29T124835427970 -> 2026-11-29T135051979515 | 1 changed | quiet |
| 2026-11-29 | `remote/com.brofindai/brofindai` | 2026-11-28T144206386589 -> 2026-11-29T135049758497 | 1 changed | quiet |
| 2026-11-29 | `remote/org.aspern/aspern` | 2026-11-29T124734716412 -> 2026-11-29T135049334735 | 1 added | quiet |
| 2026-11-29 | `remote/io.agentsla/agentsla` | 2026-11-29T124249065429 -> 2026-11-29T135044535369 | 1 changed | quiet |
| 2026-11-29 | `remote/app.agentbit/mcp` | 2026-11-27T214111556956 -> 2026-11-29T135045983428 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.Mvp2o-ai/cuttingfloor` | 2026-11-28T083043417097 -> 2026-11-29T135045318830 | 5 changed | quiet |
| 2026-11-29 | `remote/ai.bittuitive.api/bittuitive` | 2026-11-29T124350924348 -> 2026-11-29T135042920896 | 2 changed | quiet |
| 2026-11-29 | `remote/org.polyform/polyform` | 2026-11-29T124519807993 -> 2026-11-29T135038257936 | 3 added | quiet |
| 2026-11-29 | `remote/games.markan/markan` | 2026-11-29T124436354076 -> 2026-11-29T135038552703 | 2 changed | quiet |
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

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 101205 substantive, 49173 that changed only numbers (a catalogue counter ticking, a date), 1283 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 84220 | 38424 | 45796 | 0 |
| `a2awire.com` | 4507 | 4507 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 575 | 575 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 403 | 403 | 0 | 0 |
| `revmesh2074.workers.dev` | 384 | 324 | 60 | 0 |
| `sistaminuten.se` | 299 | 8 | 0 | 291 |
| `afbudsrejser.dk` | 298 | 8 | 0 | 290 |
| `akkilahdot.fi` | 298 | 8 | 0 | 290 |
| `restplass.no` | 298 | 8 | 0 | 290 |
| `socialloop.ai` | 288 | 288 | 0 | 0 |
| 12090 other operators | 57182 | 53743 | 3317 | 122 |
