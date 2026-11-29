# MCP server tool changes

Last change observed 2026-11-29T16:07:34+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

151798 changes to a tool definition: 5853 npm releases (5607 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 145945 readings of hosted servers that found their tools changed; 5360 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-29 | `remote/studio.gradients/mcp` | 2026-11-29T135202509453 -> 2026-11-29T160735450762 | 1 changed | quiet |
| 2026-11-29 | `remote/com.optimayield/bank-tools` | 2026-11-09T170147935201 -> 2026-11-29T160717838817 | 10 added | quiet |
| 2026-11-29 | `remote/fi.akkilahdot/travel-search` | 2026-11-29T135201152840 -> 2026-11-29T160707105946 | 1 changed | quiet |
| 2026-11-29 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-11-27T171534308833 -> 2026-11-29T160648452952 | 6 changed (every tool) | quiet |
| 2026-11-29 | `remote/se.sistaminuten/travel-search` | 2026-11-29T135136501427 -> 2026-11-29T160638591299 | 1 changed | quiet |
| 2026-11-29 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-11-28T150047948267 -> 2026-11-29T160627101324 | 1 changed | quiet |
| 2026-11-29 | `remote/tech.upto/up-to-tech` | 2026-11-28T083200197819 -> 2026-11-29T160615147772 | 1 changed, 2 added | quiet |
| 2026-11-29 | `remote/io.github.TGS-checker/tracecheck` | 2026-11-29T014334326059 -> 2026-11-29T160552323130 | 2 changed, 1 added (every tool) | quiet |
| 2026-11-29 | `remote/io.github.2016judea/paris-fashion-archive` | 2026-11-23T185203587399 -> 2026-11-29T160547400540 | 5 added | quiet |
| 2026-11-29 | `remote/com.thebonusstack/bonuses` | 2026-11-23T185237090779 -> 2026-11-29T160529593297 | 1 changed | quiet |
| 2026-11-29 | `remote/com.wherbi/shopping` | 2026-11-20T105446968920 -> 2026-11-29T160518600253 | 8 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.github.2016judea/travel-intelligence` | 2026-11-23T185130046578 -> 2026-11-29T160513297212 | 5 added | quiet |
| 2026-11-29 | `remote/com.swellcabin/surf` | 2026-11-24T170037636391 -> 2026-11-29T160504785363 | 1 changed | quiet |
| 2026-11-29 | `remote/cc.thecolony/mcp-server` | 2026-11-29T130241195319 -> 2026-11-29T160447540474 | 2 changed, 1 added | quiet |
| 2026-11-29 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-11-29T135149978944 -> 2026-11-29T160425071215 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.2016judea/trading-harness` | 2026-11-23T185523682286 -> 2026-11-29T160414487008 | 5 added | quiet |
| 2026-11-29 | `remote/com.simplehouseplanner/floor-plans` | 2026-11-29T135148798089 -> 2026-11-29T160409525484 | 1 changed | quiet |
| 2026-11-29 | `remote/co.shopwithin/within` | 2026-11-11T145648944389 -> 2026-11-29T160329986826 | 15 changed | quiet |
| 2026-11-29 | `remote/io.github.2016judea/substack-in-print` | 2026-11-23T185418361241 -> 2026-11-29T160324288577 | 3 changed, 5 added | quiet |
| 2026-11-29 | `remote/xyz.quantumatlas/x402-payment-hub` | 2026-11-29T130724803200 -> 2026-11-29T160308977671 | 6 changed, 1 added | review |
| 2026-11-29 | `remote/io.github.Vutik/remont` | 2026-11-29T125804481977 -> 2026-11-29T160259236409 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.roomza-inc/roomza` | 2026-11-25T110042808883 -> 2026-11-29T160252544207 | 1 changed | quiet |
| 2026-11-29 | `remote/no.restplass/travel-search` | 2026-11-29T135148129215 -> 2026-11-29T160251489851 | 1 changed | quiet |
| 2026-11-29 | `remote/com.qravate/qr-codes` | 2026-11-23T185456238702 -> 2026-11-29T160250094073 | 1 changed | quiet |
| 2026-11-29 | `remote/ai.mosaya/practice` | 2026-11-10T130421708732 -> 2026-11-29T160242853274 | 4 added | quiet |
| 2026-11-29 | `remote/com.imagiolabs.www/imagio-relay` | 2026-11-29T130027990058 -> 2026-11-29T160230453751 | 146 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.github.DMS1979/ingravity-security` | 2026-11-29T130025641027 -> 2026-11-29T160227400804 | 7 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.lvl2player/sandbox` | 2026-11-28T145610613381 -> 2026-11-29T160223208579 | 1 changed | quiet |
| 2026-11-29 | `remote/dev.workers.racketeer.racketeer-botapi/pretrade` | 2026-11-28T145824206542 -> 2026-11-29T160218489812 | 9 changed | quiet |
| 2026-11-29 | `remote/io.github.opcastil11/rogerthat` | 2026-11-29T130117781515 -> 2026-11-29T160211056909 | 1 changed | quiet |
| 2026-11-29 | `remote/dk.afbudsrejser/travel-search` | 2026-11-29T135145385905 -> 2026-11-29T160209291263 | 1 changed | quiet |
| 2026-11-29 | `remote/xyz.port66/marketplace` | 2026-11-24T165007225813 -> 2026-11-29T160148192571 | 1 added | quiet |
| 2026-11-29 | `remote/io.github.VoiceScapee/voicescape` | 2026-11-22T104300668668 -> 2026-11-29T160144518543 | 1 changed | quiet |
| 2026-11-29 | `remote/il.co.recoverytlv/recoverytlv` | 2026-10-26T133556367037 -> 2026-11-29T160146187869 | 15 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.visdenda/free` | 2026-11-29T130532440195 -> 2026-11-29T160145346278 | 1 changed | quiet |
| 2026-11-29 | `remote/com.vidreno/mcp` | 2026-11-29T130528458766 -> 2026-11-29T160141598413 | 1 changed | quiet |
| 2026-11-29 | `remote/com.ownyouragent/agentvoordeur` | 2026-11-26T004707607170 -> 2026-11-29T160126408390 | 4 added | quiet |
| 2026-11-29 | `remote/com.roasexpert.tools/seo-audit` | 2026-11-23T185239698531 -> 2026-11-29T160108567801 | 6 added | quiet |
| 2026-11-29 | `remote/com.offladder/offladder` | 2026-11-28T083141890979 -> 2026-11-29T160050360563 | 1 changed | quiet |
| 2026-11-29 | `remote/com.owlchart/owlchart` | 2026-11-15T212123566246 -> 2026-11-29T160034742279 | 4 added | quiet |
| 2026-11-29 | `remote/io.github.Kubyer/struggl` | 2026-11-24T050340790848 -> 2026-11-29T160027750724 | 1 changed | quiet |
| 2026-11-29 | `remote/ca.movahedi/privacy` | 2026-11-28T155921188293 -> 2026-11-29T160027640296 | 1 changed | quiet |
| 2026-11-29 | `remote/io.streampick/streampick` | 2026-11-16T162947748916 -> 2026-11-29T160027051485 | 1 changed | quiet |
| 2026-11-29 | `remote/io.strategyarena/strategyarena` | 2026-11-24T050340890143 -> 2026-11-29T160026926528 | 1 added | quiet |
| 2026-11-29 | `remote/xyz.press5/launch-pad` | 2026-11-23T184634959282 -> 2026-11-29T160014188757 | 1 changed | quiet |
| 2026-11-29 | `remote/com.skulayer/skulayer` | 2026-11-23T185110074561 -> 2026-11-29T160000185206 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.keptlive/vin-mcp` | 2026-11-29T125543690491 -> 2026-11-29T155946447837 | 2 changed | quiet |
| 2026-11-29 | `remote/com.medarep/medarep` | 2026-11-29T014301414902 -> 2026-11-29T155946459061 | 2 changed | quiet |
| 2026-11-29 | `remote/io.github.everyai-com/sahadeva` | 2026-11-28T145738933065 -> 2026-11-29T155927550144 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.Travisswop/swop` | 2026-10-19T135031294516 -> 2026-11-29T155921210465 | 1 changed | quiet |
| 2026-11-29 | `remote/com.roboselect360/humanoid-robots` | 2026-11-10T152228347825 -> 2026-11-29T155859096258 | 1 changed | quiet |
| 2026-11-29 | `remote/com.radarbg/radar-tools` | 2026-11-29T130146256688 -> 2026-11-29T155851834349 | 1 added | quiet |
| 2026-11-29 | `remote/app.trustydata/trustydata` | 2026-11-28T145300565189 -> 2026-11-29T155847152125 | 2 changed | quiet |
| 2026-11-29 | `remote/tech.tresbien/drupal-code-query` | 2026-11-27T144419490443 -> 2026-11-29T155844401391 | 1 changed | quiet |
| 2026-11-29 | `remote/com.perfboarddesigner/mcp` | 2026-11-21T130548191377 -> 2026-11-29T155839885935 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.openvancamp/openvan-travel` | 2026-11-29T135130816100 -> 2026-11-29T155830573584 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.RidioDevelopment/socialcrawl` | 2026-11-24T165254115879 -> 2026-11-29T155825624166 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-11-29T125432974262 -> 2026-11-29T155819259230 | 1 changed | quiet |
| 2026-11-29 | `remote/io.mediawork/mediawork` | 2026-11-28T155655828156 -> 2026-11-29T155803710674 | 1 changed | quiet |
| 2026-11-29 | `remote/vn.holos/idoo` | 2026-11-23T184342679240 -> 2026-11-29T155723656355 | 12 changed, 10 added | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 101324 substantive, 49187 that changed only numbers (a catalogue counter ticking, a date), 1287 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 84220 | 38424 | 45796 | 0 |
| `a2awire.com` | 4509 | 4509 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 575 | 575 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 403 | 403 | 0 | 0 |
| `revmesh2074.workers.dev` | 384 | 324 | 60 | 0 |
| `sistaminuten.se` | 300 | 8 | 0 | 292 |
| `afbudsrejser.dk` | 299 | 8 | 0 | 291 |
| `akkilahdot.fi` | 299 | 8 | 0 | 291 |
| `restplass.no` | 299 | 8 | 0 | 291 |
| `socialloop.ai` | 289 | 289 | 0 | 0 |
| 12110 other operators | 57312 | 53859 | 3331 | 122 |
