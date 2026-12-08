# MCP server tool changes

Last change observed 2026-12-08T16:02:21+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

167819 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161482 readings of hosted servers that found their tools changed; 5974 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-08 | `remote/best.opendata.x402/web-intelligence` | 2026-12-07T090317944731 -> 2026-12-08T160230002587 | 301 changed (every tool) | quiet |
| 2026-12-08 | `remote/com.vibedgames/platform` | 2026-12-08T024101764990 -> 2026-12-08T160228767236 | 1 changed | quiet |
| 2026-12-08 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-08T024058094684 -> 2026-12-08T160224778125 | 6 changed (every tool) | quiet |
| 2026-12-08 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-08T024048868468 -> 2026-12-08T160221354225 | 1 changed | quiet |
| 2026-12-08 | `remote/com.stunlist/stunlist` | 2026-12-06T230114996781 -> 2026-12-08T160206444211 | 6 added | review |
| 2026-12-08 | `remote/ai.swapwire/contractor-licenses` | 2026-12-06T015812314185 -> 2026-12-08T160206639108 | 2 changed, 1 added | quiet |
| 2026-12-08 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-08T024024192875 -> 2026-12-08T160203047593 | 1 changed | quiet |
| 2026-12-08 | `remote/com.caelaralabs/seo` | 2026-12-06T230111897848 -> 2026-12-08T160159316114 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-06T140225593355 -> 2026-12-08T160203085040 | 3 changed | quiet |
| 2026-12-08 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-08T024019702346 -> 2026-12-08T160158894414 | 1 changed | quiet |
| 2026-12-08 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-08T024016133807 -> 2026-12-08T160155716887 | 3 changed, 5 added | review |
| 2026-12-08 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-08T024007583595 -> 2026-12-08T160151194007 | 3 changed, 5 added | review |
| 2026-12-08 | `remote/com.phantompipe/phantom-pipe` | 2026-12-08T024000152932 -> 2026-12-08T160149741618 | 1 changed, 1 added | quiet |
| 2026-12-08 | `remote/io.github.donofdebt/ouncescout` | 2026-12-07T090234268692 -> 2026-12-08T160144642468 | 2 added | quiet |
| 2026-12-08 | `remote/network.moonbeam.next/api-onesource-io` | 2026-12-08T023955957592 -> 2026-12-08T160144327961 | 1 added, 1 removed | quiet |
| 2026-12-08 | `remote/io.l3r/mcp` | 2026-12-08T023941809863 -> 2026-12-08T160132727512 | 5 changed | quiet |
| 2026-12-08 | `remote/io.kompare/search` | 2026-12-08T023940923674 -> 2026-12-08T160132493589 | 2 changed | quiet |
| 2026-12-08 | `remote/dev.kitscout/kitscout` | 2026-12-07T090213016153 -> 2026-12-08T160128654954 | 1 changed | quiet |
| 2026-12-08 | `remote/com.jojapi/sms-verify` | 2026-12-07T090212787792 -> 2026-12-08T160127235012 | 1 changed | quiet |
| 2026-12-08 | `remote/pl.kiedysport/sport` | 2026-12-08T023925315041 -> 2026-12-08T160120861126 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.inchwormz/iter0-mcp` | 2026-12-07T090204215864 -> 2026-12-08T160117834200 | 1 changed | quiet |
| 2026-12-08 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-07T090155477081 -> 2026-12-08T160110853636 | 1 added | quiet |
| 2026-12-08 | `remote/com.ksaworks/goldcoach` | 2026-12-06T230040529003 -> 2026-12-08T160115646608 | 1 changed | quiet |
| 2026-12-08 | `remote/com.getstandbyhome/be-ready-uk` | 2026-12-08T023920106928 -> 2026-12-08T160111125673 | 5 changed | quiet |
| 2026-12-08 | `remote/com.caelaralabs/crypto` | 2026-12-06T230035381458 -> 2026-12-08T160101867626 | 1 changed | quiet |
| 2026-12-08 | `remote/com.caelaralabs/compliance` | 2026-12-06T230034361421 -> 2026-12-08T160106735364 | 1 changed | quiet |
| 2026-12-08 | `remote/com.checkneatly/neatly` | 2026-12-06T015741191287 -> 2026-12-08T160101391148 | 2 changed | quiet |
| 2026-12-08 | `remote/io.github.beneb89/changegamer` | 2026-12-06T140122327780 -> 2026-12-08T160101009934 | 1 changed | quiet |
| 2026-12-08 | `remote/io.deeplead/deeplead` | 2026-12-08T023904875852 -> 2026-12-08T160100774198 | 2 changed | quiet |
| 2026-12-08 | `remote/com.enhancedint/es-luxury` | 2026-12-07T090139297180 -> 2026-12-08T160101035513 | 2 changed | quiet |
| 2026-12-08 | `remote/com.vidreno/mcp` | 2026-12-08T023904214990 -> 2026-12-08T160100042727 | 7 changed | review |
| 2026-12-08 | `remote/com.trendtemplate/templates` | 2026-12-08T023901072213 -> 2026-12-08T160056491146 | 2 changed | quiet |
| 2026-12-08 | `remote/com.trackerhacker/mcp` | 2026-12-08T023902621478 -> 2026-12-08T160057180367 | 3 added | quiet |
| 2026-12-08 | `remote/app.seatsherpa/rides` | 2026-12-07T090123237964 -> 2026-12-08T160052905696 | 5 changed | quiet |
| 2026-12-08 | `remote/com.thewellnesslondon/mcp` | 2026-12-06T230033020050 -> 2026-12-08T160049957536 | 1 changed | quiet |
| 2026-12-08 | `remote/xyz.octio/octio` | 2026-12-08T023911544950 -> 2026-12-08T160049535152 | 2 changed, 3 added | quiet |
| 2026-12-08 | `remote/studio.gradients/mcp` | 2026-12-08T023911088570 -> 2026-12-08T160049924419 | 1 changed | quiet |
| 2026-12-08 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-08T023910011599 -> 2026-12-08T160048596015 | 1 changed | quiet |
| 2026-12-08 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-06T140201918216 -> 2026-12-08T160050231007 | 1 added | quiet |
| 2026-12-08 | `remote/ca.ovh.vps.vps-e972671e/chrysalis` | 2026-12-08T023912226035 -> 2026-12-08T160050028960 | 1 changed, 2 added | quiet |
| 2026-12-08 | `remote/ru.arckep/mcp` | 2026-12-08T023851986175 -> 2026-12-08T160058995430 | 2 changed | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso.7` | 2026-12-08T023850210022 -> 2026-12-08T160050615403 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso.1` | 2026-12-08T023854865621 -> 2026-12-08T160054580294 | 14 changed | quiet |
| 2026-12-08 | `remote/app.sallim/korea-realty` | 2026-12-06T140121391893 -> 2026-12-08T160050215593 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.richardsolomou/praetorium` | 2026-12-08T023859280905 -> 2026-12-08T160050866123 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso.6` | 2026-12-08T023851225860 -> 2026-12-08T160049356778 | 14 changed | quiet |
| 2026-12-08 | `remote/com.radarbg/radar-tools` | 2026-12-08T023859242413 -> 2026-12-08T160050915073 | 40 changed, 15 added | review |
| 2026-12-08 | `remote/com.daedalmap/volcanoes` | 2026-12-08T023846296713 -> 2026-12-08T160046193064 | 1 changed | quiet |
| 2026-12-08 | `remote/com.daedalmap/un_sdg` | 2026-12-08T023846156328 -> 2026-12-08T160046171243 | 1 changed | quiet |
| 2026-12-08 | `remote/com.daedalmap/tornadoes` | 2026-12-08T023845865737 -> 2026-12-08T160046197903 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-08T023907731030 -> 2026-12-08T160045233518 | 1 changed | quiet |
| 2026-12-08 | `remote/com.x402toolshop/tools` | 2026-12-07T090123383283 -> 2026-12-08T160045491817 | 1 changed | quiet |
| 2026-12-08 | `remote/com.socalpitch/socal-pitch` | 2026-12-08T023909044852 -> 2026-12-08T160048270094 | 4 changed | quiet |
| 2026-12-08 | `remote/com.daedalmap/hurricanes` | 2026-12-08T023845856838 -> 2026-12-08T160045303099 | 1 changed | quiet |
| 2026-12-08 | `remote/com.daedalmap/earthquakes` | 2026-12-08T023845599364 -> 2026-12-08T160045278769 | 1 changed | quiet |
| 2026-12-08 | `remote/ai.zestli/commerce` | 2026-12-06T140056287927 -> 2026-12-08T160046215253 | 1 changed | quiet |
| 2026-12-08 | `remote/org.polyform/polyform` | 2026-12-08T023844747072 -> 2026-12-08T160046007378 | 111 changed, 40 added | quiet |
| 2026-12-08 | `remote/dev.knowapi/data` | 2026-12-08T023843131816 -> 2026-12-08T160044441953 | 1 changed | quiet |
| 2026-12-08 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-06T015729260011 -> 2026-12-08T160044280207 | 1 changed | review |
| 2026-12-08 | `remote/com.field-viewer/field-viewer` | 2026-12-08T023844435657 -> 2026-12-08T160045234699 | 2 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113002 substantive, 53483 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 404 | 342 | 62 | 0 |
| `hermoso.ai` | 355 | 354 | 1 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `socialloop.ai` | 309 | 309 | 0 | 0 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65236 | 60724 | 4079 | 433 |
