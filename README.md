# MCP server tool changes

Last change observed 2026-12-05T17:34:54+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

166657 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 160320 readings of hosted servers that found their tools changed; 5906 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-05 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-04T233845788834 -> 2026-12-05T173456429483 | 6 changed (every tool) | quiet |
| 2026-12-05 | `remote/best.opendata.x402/web-intelligence` | 2026-12-05T083506623444 -> 2026-12-05T173455646797 | 266 changed, 6 added (every tool) | quiet |
| 2026-12-05 | `remote/com.avectic/pa-logiq` | 2026-12-04T233839730294 -> 2026-12-05T173453401805 | 3 changed | quiet |
| 2026-12-05 | `remote/ro.fisaedu/fise-de-lucru` | 2026-12-04T153100730997 -> 2026-12-05T173451682008 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-04T114348108397 -> 2026-12-05T173450191911 | 3 changed | quiet |
| 2026-12-05 | `remote/io.github.TMcodingarc/bull-otc` | 2026-12-05T083500366109 -> 2026-12-05T173450629426 | 10 changed, 5 added | review |
| 2026-12-05 | `remote/com.worldofcine/movie-discovery` | 2026-12-04T233828046918 -> 2026-12-05T173448324428 | 6 changed | quiet |
| 2026-12-05 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-04T140359104602 -> 2026-12-05T173447695973 | 1 changed | quiet |
| 2026-12-05 | `remote/ai.whatsupin/events` | 2026-12-05T083455573660 -> 2026-12-05T173446592280 | 3 changed | quiet |
| 2026-12-05 | `remote/dev.tanod/tanod` | 2026-12-05T083437599930 -> 2026-12-05T173442599912 | 11 changed | quiet |
| 2026-12-05 | `remote/pl.podziemieanalityczne/dane` | 2026-12-04T013604222490 -> 2026-12-05T173439761351 | 1 changed | quiet |
| 2026-12-05 | `remote/net.swaptitan/swaptitan` | 2026-12-04T013708892999 -> 2026-12-05T173439543732 | 6 changed | quiet |
| 2026-12-05 | `remote/com.stunlist/stunlist` | 2026-12-04T233804451280 -> 2026-12-05T173438501244 | 1 added | quiet |
| 2026-12-05 | `remote/io.github.openaccountants/openaccountants` | 2026-12-04T013603444104 -> 2026-12-05T173439234542 | 1 changed | quiet |
| 2026-12-05 | `remote/com.moedux/financas` | 2026-12-05T083254123279 -> 2026-12-05T173439922815 | 1 changed, 3 added | review |
| 2026-12-05 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-04T114047621870 -> 2026-12-05T173437455350 | 1 changed | quiet |
| 2026-12-05 | `remote/io.deeplead/deeplead` | 2026-12-04T114824794330 -> 2026-12-05T173435275535 | 3 changed | quiet |
| 2026-12-05 | `remote/ai.sfomo/events` | 2026-12-04T114044515754 -> 2026-12-05T173435544685 | 3 changed | quiet |
| 2026-12-05 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-05T083425173032 -> 2026-12-05T173434109319 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-04T140305736354 -> 2026-12-05T173432460874 | 2 changed | quiet |
| 2026-12-05 | `remote/org.windowsticker/window-sticker` | 2026-12-04T114751005681 -> 2026-12-05T173433546639 | 1 changed | quiet |
| 2026-12-05 | `remote/com.webhook-studio/webhooks` | 2026-12-03T081208393870 -> 2026-12-05T173431335150 | 1 changed, 1 added | quiet |
| 2026-12-05 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-05T083419904166 -> 2026-12-05T173429706578 | 3 added | review |
| 2026-12-05 | `remote/pro.aethel/company-interviews` | 2026-12-04T233746363592 -> 2026-12-05T173428515357 | 1 changed | quiet |
| 2026-12-05 | `remote/com.phantompipe/phantom-pipe` | 2026-12-05T083419029329 -> 2026-12-05T173428512019 | 3 added | quiet |
| 2026-12-05 | `remote/com.tutuesim/esim` | 2026-12-03T081121015596 -> 2026-12-05T173428877577 | 1 changed | quiet |
| 2026-12-05 | `remote/io.outil/outil` | 2026-12-04T233728226078 -> 2026-12-05T173427736133 | 489 changed, 2 added (every tool) | quiet |
| 2026-12-05 | `remote/com.padconsole/padconsole` | 2026-12-04T233729010306 -> 2026-12-05T173427421568 | 5 changed (every tool) | quiet |
| 2026-12-05 | `remote/com.trendtemplate/templates` | 2026-12-05T083234063328 -> 2026-12-05T173425521654 | 2 changed | quiet |
| 2026-12-05 | `remote/com.onefindme/search` | 2026-12-04T113836318565 -> 2026-12-05T173424792587 | 1 added | quiet |
| 2026-12-05 | `remote/io.github.sathya-sankaran/mugilu` | 2026-12-04T152351072374 -> 2026-12-05T173424282225 | 1 changed | quiet |
| 2026-12-05 | `remote/com.trackerhacker/mcp` | 2026-12-05T083233165086 -> 2026-12-05T173424903349 | 9 changed, 1 added | quiet |
| 2026-12-05 | `remote/org.thewileyrule/public` | 2026-12-04T140253100321 -> 2026-12-05T173423488925 | 1 changed | quiet |
| 2026-12-05 | `remote/me.miow/miow` | 2026-12-04T013618592255 -> 2026-12-05T173421779089 | 3 changed, 5 added, 8 removed | quiet |
| 2026-12-05 | `remote/dev.tanod/ml` | 2026-12-04T233737920035 -> 2026-12-05T173422725541 | 3 changed | quiet |
| 2026-12-05 | `remote/io.github.Fizzl13/x402-doctor` | 2026-12-04T154009256689 -> 2026-12-05T173420785460 | 1 changed | quiet |
| 2026-12-05 | `remote/dev.tanod/chain` | 2026-12-04T233738082877 -> 2026-12-05T173422697383 | 3 changed | quiet |
| 2026-12-05 | `remote/io.github.RidioDevelopment/socialcrawl` | 2026-12-04T113649555011 -> 2026-12-05T173419496969 | 1 changed | quiet |
| 2026-12-05 | `remote/com.splitscanner/mcp` | 2026-12-04T152216246869 -> 2026-12-05T173420484632 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.Mapsdata-io/mapsdata` | 2026-12-04T233840683953 -> 2026-12-05T173418420125 | 1 changed | quiet |
| 2026-12-05 | `remote/dev.stepcode/stepcode` | 2026-12-03T081007197784 -> 2026-12-05T173418157834 | 1 changed | quiet |
| 2026-12-05 | `remote/com.raiselens/raise-lens` | 2026-12-05T083409173532 -> 2026-12-05T173418045091 | 2 added | quiet |
| 2026-12-05 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-05T083259802394 -> 2026-12-05T173418494419 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.LouisLin0723/fatestar-ziwei` | 2026-12-04T233838282039 -> 2026-12-05T173418761655 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.jgmale123/blockchainiq-x402-remote` | 2026-12-04T140315815505 -> 2026-12-05T173415975848 | 1 added | quiet |
| 2026-12-05 | `remote/io.l3r/mcp` | 2026-12-05T083405116331 -> 2026-12-05T173415120078 | 1 changed | quiet |
| 2026-12-05 | `remote/io.kompare/search` | 2026-12-04T233659012076 -> 2026-12-05T173415874349 | 2 changed | quiet |
| 2026-12-05 | `remote/com.siroagent/siro` | 2026-12-04T114446671895 -> 2026-12-05T173414960156 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.sorzio/sorzio` | 2026-12-05T083302572151 -> 2026-12-05T173414060923 | 5 changed | quiet |
| 2026-12-05 | `remote/xyz.octio/octio` | 2026-12-04T233904552284 -> 2026-12-05T173413100276 | 1 changed | quiet |
| 2026-12-05 | `remote/design.overflow/mcp` | 2026-12-05T083304566975 -> 2026-12-05T173415940613 | 1 changed | quiet |
| 2026-12-05 | `remote/com.patchmcp/patch` | 2026-12-04T114849501350 -> 2026-12-05T173413204742 | 3 changed | quiet |
| 2026-12-05 | `remote/studio.gradients/mcp` | 2026-12-04T233902081610 -> 2026-12-05T173412996214 | 1 changed | quiet |
| 2026-12-05 | `remote/com.dilutionscan/mcp` | 2026-12-04T151936692986 -> 2026-12-05T173413429485 | 1 changed | quiet |
| 2026-12-05 | `remote/com.cuberithm.mcp/rotospider-layout` | 2026-12-03T080344497206 -> 2026-12-05T173413863663 | 1 changed | quiet |
| 2026-12-05 | `remote/com.croisa/mcp` | 2026-12-04T013534917314 -> 2026-12-05T173411505931 | 3 changed | quiet |
| 2026-12-05 | `remote/io.github.Trav-Flo/traverse-marktdaten` | 2026-12-04T233825724734 -> 2026-12-05T173410373971 | 3 changed | quiet |
| 2026-12-05 | `remote/io.github.Red-Center-Studio/rcs-tools` | 2026-12-04T114309833906 -> 2026-12-05T173409625126 | 6 changed (every tool) | quiet |
| 2026-12-05 | `remote/io.github.Damien829/aipaygen` | 2026-12-04T013555984154 -> 2026-12-05T173409945607 | 10 changed, 2 added | review |
| 2026-12-05 | `remote/com.radarbg/radar-tools` | 2026-12-05T083213810032 -> 2026-12-05T173410741971 | 16 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 112007 substantive, 53318 that changed only numbers (a catalogue counter ticking, a date), 1332 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4977 | 4977 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 605 | 605 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 395 | 335 | 60 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| `socialloop.ai` | 303 | 303 | 0 | 0 |
| 13088 other operators | 64140 | 60092 | 3917 | 131 |
