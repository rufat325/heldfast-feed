# MCP server tool changes

Last change observed 2026-12-06T14:02:36+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

167110 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 160773 readings of hosted servers that found their tools changed; 5944 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-06 | `remote/com.vibedgames/platform` | 2026-12-04T114450966759 -> 2026-12-06T140237515371 | 1 changed | quiet |
| 2026-12-06 | `remote/best.opendata.x402/web-intelligence` | 2026-12-05T173455646797 -> 2026-12-06T140237873498 | 3 changed, 29 added | quiet |
| 2026-12-06 | `remote/ai.startuphub/startuphub` | 2026-12-04T114437036443 -> 2026-12-06T140237542327 | 13 changed | quiet |
| 2026-12-06 | `remote/io.github.andzar22/offstereo` | 2026-12-04T114418087213 -> 2026-12-06T140235565742 | 2 changed, 1 added | quiet |
| 2026-12-06 | `remote/ro.fisaedu/fise-de-lucru` | 2026-12-05T173451682008 -> 2026-12-06T140234697319 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-05T173450191911 -> 2026-12-06T140234573582 | 4 changed, 1 added, 1 removed | quiet |
| 2026-12-06 | `remote/io.github.dimabalony/whentofly` | 2026-12-06T015820645747 -> 2026-12-06T140231950545 | 1 changed | quiet |
| 2026-12-06 | `remote/com.worldofcine/movie-discovery` | 2026-12-05T173448324428 -> 2026-12-06T140231491610 | 9 changed (every tool) | quiet |
| 2026-12-06 | `remote/com.wintraits/wintraits` | 2026-12-06T015819675733 -> 2026-12-06T140232637915 | 1 changed | quiet |
| 2026-12-06 | `remote/ai.whatsupin/events` | 2026-12-06T015818710534 -> 2026-12-06T140230349390 | 1 changed | quiet |
| 2026-12-06 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-05T173447695973 -> 2026-12-06T140231693492 | 1 changed | quiet |
| 2026-12-06 | `remote/com.tickmarkbooks/mcp` | 2026-12-04T114202498505 -> 2026-12-06T140227854831 | 2 changed | quiet |
| 2026-12-06 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-05T173437455350 -> 2026-12-06T140223059458 | 1 changed | quiet |
| 2026-12-06 | `remote/com.idosgames/platform` | 2026-12-05T083429018308 -> 2026-12-06T140222732476 | 3 changed | quiet |
| 2026-12-06 | `remote/io.github.SidneyBissoli/senado-br-mcp-cloudflare` | 2026-12-05T083426244387 -> 2026-12-06T140221084032 | 3 changed | quiet |
| 2026-12-06 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-05T083429860165 -> 2026-12-06T140225593355 | 3 changed | quiet |
| 2026-12-06 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-06T015809198028 -> 2026-12-06T140219600145 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-06T015805958865 -> 2026-12-06T140216775053 | 5 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/linkedin-full-profile` | 2026-12-06T015805773921 -> 2026-12-06T140216888726 | 1 added | review |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/linkedin-company-scraper` | 2026-12-06T015805795101 -> 2026-12-06T140216572630 | 1 added | review |
| 2026-12-06 | `remote/com.professorotter/activities` | 2026-12-06T015806622101 -> 2026-12-06T140217672021 | 2 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-06T015805479881 -> 2026-12-06T140216358521 | 1 changed, 1 added | review |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-06T015805058646 -> 2026-12-06T140216217241 | 5 changed | quiet |
| 2026-12-06 | `remote/com.partstable/mcp` | 2026-12-05T083418652702 -> 2026-12-06T140216180447 | 1 changed | quiet |
| 2026-12-06 | `remote/network.moonbeam.next/api-onesource-io` | 2026-12-06T015803861658 -> 2026-12-06T140214590147 | 1 added, 1 removed | quiet |
| 2026-12-06 | `remote/io.github.corsur/swarm-tips` | 2026-12-04T113656132416 -> 2026-12-06T140211280331 | 4 changed | quiet |
| 2026-12-06 | `remote/swiss.openhelvetia/gateway` | 2026-12-04T113611185000 -> 2026-12-06T140208511742 | 14 changed, 9 added | quiet |
| 2026-12-06 | `remote/pl.qualityisland/mcp` | 2026-12-04T113627317719 -> 2026-12-06T140210014306 | 7 changed (every tool) | quiet |
| 2026-12-06 | `remote/io.kompare/search` | 2026-12-05T173415874349 -> 2026-12-06T140208392477 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.kitscout/kitscout` | 2026-12-05T083404188257 -> 2026-12-06T140205707447 | 1 changed | quiet |
| 2026-12-06 | `remote/com.thewellnesslondon/mcp` | 2026-12-04T114910623042 -> 2026-12-06T140206184588 | 1 changed | quiet |
| 2026-12-06 | `remote/xyz.octio/octio` | 2026-12-05T173413100276 -> 2026-12-06T140204720936 | 4 changed, 3 added | quiet |
| 2026-12-06 | `remote/com.patchmcp/patch` | 2026-12-05T173413204742 -> 2026-12-06T140204678560 | 3 changed | quiet |
| 2026-12-06 | `remote/com.jojapi/sms-verify` | 2026-12-05T083404149861 -> 2026-12-06T140207311564 | 2 changed | quiet |
| 2026-12-06 | `remote/studio.gradients/mcp` | 2026-12-06T015744868538 -> 2026-12-06T140204322964 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.grzesir/botspot-trading` | 2026-12-04T113421229861 -> 2026-12-06T140204261863 | 2 changed | quiet |
| 2026-12-06 | `remote/com.croisa/mcp` | 2026-12-05T173411505931 -> 2026-12-06T140203117079 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.qxxx5vyd77-byte/directors-lookbook` | 2026-12-05T083357728619 -> 2026-12-06T140201364746 | 1 changed | quiet |
| 2026-12-06 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-04T114727145906 -> 2026-12-06T140201918216 | 1 changed | quiet |
| 2026-12-06 | `remote/pl.kiedysport/sport` | 2026-12-05T083355925716 -> 2026-12-06T140200926085 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.inchwormz/iter0-mcp` | 2026-12-04T113218031443 -> 2026-12-06T140157800826 | 3 changed | quiet |
| 2026-12-06 | `remote/com.theagentsindex/mcp` | 2026-12-04T114612547604 -> 2026-12-06T140157553998 | 2 changed | quiet |
| 2026-12-06 | `remote/ai.instabids/instabids` | 2026-12-04T013540592691 -> 2026-12-06T140157459582 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-05T083349934962 -> 2026-12-06T140156088058 | 1 added | quiet |
| 2026-12-06 | `remote/com.scriptmasterlabs/hive402` | 2026-12-04T233629127487 -> 2026-12-06T140155771123 | 11 changed | quiet |
| 2026-12-06 | `remote/io.github.orphik/specprism` | 2026-12-04T013508045670 -> 2026-12-06T140152495240 | 1 added | quiet |
| 2026-12-06 | `remote/io.github.solvettle/solvettle` | 2026-12-05T083242118708 -> 2026-12-06T140157267177 | 1 changed, 11 added | quiet |
| 2026-12-06 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-06T015715956564 -> 2026-12-06T140152628603 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.suprraz/webzum` | 2026-12-04T013538065389 -> 2026-12-06T140151188383 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-06T015732192937 -> 2026-12-06T140151011609 | 1 changed | quiet |
| 2026-12-06 | `remote/ai.vizoo/vizooai` | 2026-12-06T015715107105 -> 2026-12-06T140153116254 | 12 changed, 11 added | review |
| 2026-12-06 | `remote/ai.shorti/shorti` | 2026-12-04T233824760799 -> 2026-12-06T140210442313 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.Trav-Flo/traverse-marktdaten` | 2026-12-05T173410373971 -> 2026-12-06T140148382211 | 4 changed, 1 added | quiet |
| 2026-12-06 | `remote/io.github.TokyoFuturo/tokyo-futuro` | 2026-12-05T083251963346 -> 2026-12-06T140148892659 | 3 added | quiet |
| 2026-12-06 | `remote/com.outreach2day/mcp` | 2026-12-04T114239021848 -> 2026-12-06T140148189392 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.PascalSun/talk2geo` | 2026-12-04T114034841050 -> 2026-12-06T140148969939 | 1 changed | quiet |
| 2026-12-06 | `remote/il.co.taseli/taseli.1` | 2026-12-06T015711264389 -> 2026-12-06T140146842864 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/reclame-aqui-scraper` | 2026-12-06T015726145032 -> 2026-12-06T140145918063 | 1 changed, 10 added, 8 removed | review |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/google-maps-business-leads` | 2026-12-06T015725775269 -> 2026-12-06T140145771382 | 1 changed, 1 added | review |
| 2026-12-06 | `remote/work.agentexchange/chain-reads` | 2026-12-04T114014763827 -> 2026-12-06T140145537393 | 1 removed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 112403 substantive, 53373 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 401 | 340 | 61 | 0 |
| `hermoso.ai` | 316 | 315 | 1 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| 13088 other operators | 64570 | 60467 | 3970 | 133 |
