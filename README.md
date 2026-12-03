# MCP server tool changes

Last change observed 2026-12-03T08:16:43+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

162177 changes to a tool definition: 6215 npm releases (5969 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 155962 readings of hosted servers that found their tools changed; 5704 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-03 | `remote/com.qconsultai/qconsul-booking` | 2026-12-02T221446318560 -> 2026-12-03T081648116525 | 1 added | quiet |
| 2026-12-03 | `remote/xyz.quantumatlas/ucp-shopping-hub` | 2026-12-02T032857986103 -> 2026-12-03T081614513000 | 1 changed | quiet |
| 2026-12-03 | `remote/best.opendata.x402/web-intelligence` | 2026-12-02T032856801992 -> 2026-12-03T081609917475 | 1 changed, 38 added | quiet |
| 2026-12-03 | `remote/com.vibedgames/platform` | 2026-12-02T221442537048 -> 2026-12-03T081601785730 | 8 changed, 17 added, 3 removed | review |
| 2026-12-03 | `remote/ai.usedby/usedby` | 2026-11-25T035027914133 -> 2026-12-03T081558574772 | 7 changed (every tool) | quiet |
| 2026-12-03 | `remote/com.test-well/testwell` | 2026-11-27T091115362314 -> 2026-12-03T081551552521 | 2 changed | quiet |
| 2026-12-03 | `remote/se.sistaminuten/travel-search` | 2026-12-02T221439597041 -> 2026-12-03T081544976108 | 1 changed | quiet |
| 2026-12-03 | `remote/com.realreturnengine/real-return-engine` | 2026-11-23T185830432751 -> 2026-12-03T081540034452 | 4 changed, 3 added (every tool) | review |
| 2026-12-03 | `remote/com.entangleeq/pay-transparency` | 2026-12-02T221437695248 -> 2026-12-03T081531907630 | 2 changed | quiet |
| 2026-12-03 | `remote/com.avectic/pa-logiq` | 2026-12-02T032813844920 -> 2026-12-03T081530643619 | 8 changed (every tool) | quiet |
| 2026-12-03 | `remote/org.omenz.www/agent-tools` | 2026-12-02T221434957911 -> 2026-12-03T081527322952 | 1 changed, 1 added | quiet |
| 2026-12-03 | `remote/io.github.girapphe/memostem` | 2026-11-30T145656583595 -> 2026-12-03T081522817439 | 1 changed | quiet |
| 2026-12-03 | `remote/pl.kalkulatorb2b/kalkulator-b2b` | 2026-11-28T145958919769 -> 2026-12-03T081509292777 | 22 changed | quiet |
| 2026-12-03 | `remote/com.integrated-ai/integrated-ai` | 2026-10-26T133855666333 -> 2026-12-03T081506595523 | 1 changed | quiet |
| 2026-12-03 | `remote/io.github.junoventures/graciebarrajiujitsu-site` | 2026-11-09T170237664965 -> 2026-12-03T081501438538 | 2 added | quiet |
| 2026-12-03 | `remote/com.gaurmon/gaurmon` | 2026-11-18T135816524441 -> 2026-12-03T081459074384 | 1 added | quiet |
| 2026-12-03 | `remote/kr.fractal/fractal-arts` | 2026-12-02T032748061251 -> 2026-12-03T081500396634 | 11 changed (every tool) | quiet |
| 2026-12-03 | `remote/io.github.junoventures/filipe-coffee` | 2026-11-09T170233340243 -> 2026-12-03T081454956273 | 2 added | quiet |
| 2026-12-03 | `remote/com.faithfriendlyjobs/jobs` | 2026-11-21T151053774578 -> 2026-12-03T081453694956 | 1 changed | quiet |
| 2026-12-03 | `remote/com.xsdhub/validation` | 2026-11-30T150251421190 -> 2026-12-03T081446024040 | 2 changed | quiet |
| 2026-12-03 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-02T221428417563 -> 2026-12-03T081443399543 | 1 changed | quiet |
| 2026-12-03 | `remote/ai.catalystdesk/mcp-server` | 2026-11-27T091043154410 -> 2026-12-03T081442254909 | 1 changed, 3 added | review |
| 2026-12-03 | `remote/io.github.Lyticscar/carlytics-vin-check` | 2026-10-26T133842987310 -> 2026-12-03T081441264379 | 1 changed, 2 added | quiet |
| 2026-12-03 | `remote/io.github.GeminiGeorge22/x402-facilitator-payto-checker` | 2026-12-02T033055926078 -> 2026-12-03T081440135779 | 1 changed | review |
| 2026-12-03 | `remote/com.zap-hosting/zapx` | 2026-12-02T221107317733 -> 2026-12-03T081433262039 | 3 added, 244 removed | quiet |
| 2026-12-03 | `remote/io.github.GeminiGeorge22/yugioh-sim` | 2026-12-02T033237272400 -> 2026-12-03T081432569760 | 4 changed | review |
| 2026-12-03 | `remote/no.apier/mcp` | 2026-12-02T032720762067 -> 2026-12-03T081430863091 | 1 changed | quiet |
| 2026-12-03 | `remote/com.ticketfairy/ticket-fairy-public-events` | 2026-11-28T083203022023 -> 2026-12-03T081429945743 | 15 changed | quiet |
| 2026-12-03 | `remote/io.github.junoventures/tatuape-sampa-br` | 2026-11-26T134740347632 -> 2026-12-03T081428581933 | 2 added | quiet |
| 2026-12-03 | `remote/com.techfabric/techfabric` | 2026-11-25T110435285048 -> 2026-12-03T081429091693 | 1 added | quiet |
| 2026-12-03 | `remote/com.aigregator/ai-tools` | 2026-10-26T133821603742 -> 2026-12-03T081427147229 | 5 changed (every tool) | quiet |
| 2026-12-03 | `remote/io.github.liad142/yedapo` | 2026-12-02T033222338099 -> 2026-12-03T081421901282 | 2 changed (every tool) | quiet |
| 2026-12-03 | `remote/de.wovitamine/catalog` | 2026-11-17T164734180621 -> 2026-12-03T081423015604 | 3 added | quiet |
| 2026-12-03 | `remote/de.wostrom/catalog` | 2026-11-17T164734104205 -> 2026-12-03T081422633160 | 3 added | quiet |
| 2026-12-03 | `remote/com.worldofcine/movie-discovery` | 2026-12-02T221424251582 -> 2026-12-03T081421547038 | 4 changed | quiet |
| 2026-12-03 | `remote/me.wehome/stays` | 2026-11-12T155126440976 -> 2026-12-03T081420915462 | 1 added | quiet |
| 2026-12-03 | `remote/com.rightshold/rightshold` | 2026-11-19T231836859406 -> 2026-12-03T081420287910 | 1 added | quiet |
| 2026-12-03 | `remote/com.uicapsule/components` | 2026-11-28T150227958689 -> 2026-12-03T081413323171 | 12 added | quiet |
| 2026-12-03 | `remote/de.wohandy/catalog` | 2026-11-17T164724609455 -> 2026-12-03T081413218213 | 3 added | quiet |
| 2026-12-03 | `remote/de.wogrill/catalog` | 2026-11-17T164723888175 -> 2026-12-03T081412657327 | 3 added | quiet |
| 2026-12-03 | `remote/de.woebike/catalog` | 2026-11-17T164722971987 -> 2026-12-03T081411795382 | 3 added | quiet |
| 2026-12-03 | `remote/com.optimayield/bank-tools` | 2026-11-29T160717838817 -> 2026-12-03T081408426546 | 1 changed | quiet |
| 2026-12-03 | `remote/io.github.mauricekleine/nonobench` | 2026-10-06T110312190565 -> 2026-12-03T081406172155 | 2 changed | quiet |
| 2026-12-03 | `remote/com.starcovery/mcp` | 2026-12-02T221101362564 -> 2026-12-03T081404423930 | 43 changed | review |
| 2026-12-03 | `remote/io.github.itsryanarmani/yogis` | 2026-11-16T163259389196 -> 2026-12-03T081402767051 | 3 added | quiet |
| 2026-12-03 | `remote/com.mexsaas/mcp` | 2026-10-17T060357764164 -> 2026-12-03T081402173736 | 2 changed | quiet |
| 2026-12-03 | `remote/net.somantic/immobiliensuche` | 2026-11-06T144842831743 -> 2026-12-03T081402209222 | 1 changed | quiet |
| 2026-12-03 | `remote/app.mathapex/worksheets` | 2026-11-23T185322113605 -> 2026-12-03T081401057676 | 1 changed | quiet |
| 2026-12-03 | `remote/il.co.makore.www/makore` | 2026-10-17T060355775291 -> 2026-12-03T081359679780 | 2 changed (every tool) | quiet |
| 2026-12-03 | `remote/xyz.quantumatlas/nft-collab-5050-hub` | 2026-12-02T221112828318 -> 2026-12-03T081356281222 | 20 changed, 7 added, 4 removed (every tool) | review |
| 2026-12-03 | `remote/io.github.roomza-inc/roomza` | 2026-11-29T160252544207 -> 2026-12-03T081356355548 | 7 changed | quiet |
| 2026-12-03 | `remote/no.restplass/travel-search` | 2026-12-02T221100373170 -> 2026-12-03T081354257739 | 1 changed | quiet |
| 2026-12-03 | `remote/ai.pulsegate/provenance` | 2026-11-18T135844629201 -> 2026-12-03T081349653479 | 1 changed | quiet |
| 2026-12-03 | `remote/io.github.Projektcampus/campus` | 2026-12-02T221100767794 -> 2026-12-03T081350356010 | 1 changed | quiet |
| 2026-12-03 | `remote/pl.podziemieanalityczne/dane` | 2026-12-02T221100150118 -> 2026-12-03T081347053407 | 3 changed | quiet |
| 2026-12-03 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-02T221421760096 -> 2026-12-03T081344424896 | 1 changed | quiet |
| 2026-12-03 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-02T221106962467 -> 2026-12-03T081342718505 | 2 changed | quiet |
| 2026-12-03 | `remote/com.frontiertechintelligence.www/companies` | 2026-12-02T221106002202 -> 2026-12-03T081341167506 | 2 changed | quiet |
| 2026-12-03 | `remote/io.github.sorzio/sorzio` | 2026-12-02T032918228119 -> 2026-12-03T081341282852 | 10 changed, 4 added | quiet |
| 2026-12-03 | `remote/com.viraloutliers/viral-outliers` | 2026-12-02T221419322466 -> 2026-12-03T081334744254 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 109646 substantive, 51212 that changed only numbers (a catalogue counter ticking, a date), 1319 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 89821 | 42340 | 47481 | 0 |
| `a2awire.com` | 4975 | 4975 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 587 | 587 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 388 | 328 | 60 | 0 |
| `sistaminuten.se` | 307 | 8 | 0 | 299 |
| `afbudsrejser.dk` | 306 | 8 | 0 | 298 |
| `akkilahdot.fi` | 306 | 8 | 0 | 298 |
| `restplass.no` | 306 | 8 | 0 | 298 |
| `socialloop.ai` | 296 | 296 | 0 | 0 |
| 12792 other operators | 61569 | 57772 | 3671 | 126 |
