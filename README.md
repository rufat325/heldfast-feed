# MCP server tool changes

Last change observed 2026-12-07T09:03:08+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

167453 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161116 readings of hosted servers that found their tools changed; 5954 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-07 | `remote/best.opendata.x402/web-intelligence` | 2026-12-06T140237873498 -> 2026-12-07T090317944731 | 3 changed | quiet |
| 2026-12-07 | `remote/com.wintraits/wintraits` | 2026-12-06T140232637915 -> 2026-12-07T090303647848 | 1 changed, 2 added | quiet |
| 2026-12-07 | `remote/io.github.dimabalony/whentofly` | 2026-12-06T140231950545 -> 2026-12-07T090303659980 | 1 changed | quiet |
| 2026-12-07 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-06T140231693492 -> 2026-12-07T090303558770 | 1 changed | quiet |
| 2026-12-07 | `remote/com.tickmarkbooks/mcp` | 2026-12-06T230119279456 -> 2026-12-07T090255541473 | 2 changed | quiet |
| 2026-12-07 | `remote/com.thefomite/fomite` | 2026-12-06T015814042862 -> 2026-12-07T090253476661 | 1 changed | quiet |
| 2026-12-07 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-06T230107430516 -> 2026-12-07T090241959210 | 1 changed | quiet |
| 2026-12-07 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-06T140219600145 -> 2026-12-07T090246515332 | 1 changed | quiet |
| 2026-12-07 | `remote/com.partstable/mcp` | 2026-12-06T140216180447 -> 2026-12-07T090237187968 | 1 changed | quiet |
| 2026-12-07 | `remote/io.github.donofdebt/ouncescout` | 2026-12-05T083416297212 -> 2026-12-07T090234268692 | 3 added | quiet |
| 2026-12-07 | `remote/me.miow/miow` | 2026-12-05T173421779089 -> 2026-12-07T090227358412 | 3 changed | quiet |
| 2026-12-07 | `remote/io.github.corsur/swarm-tips` | 2026-12-06T230055186368 -> 2026-12-07T090224788932 | 2 changed | quiet |
| 2026-12-07 | `remote/com.splitscanner/mcp` | 2026-12-05T173420484632 -> 2026-12-07T090222887648 | 1 changed | quiet |
| 2026-12-07 | `remote/io.github.RidioDevelopment/socialcrawl` | 2026-12-05T173419496969 -> 2026-12-07T090222386638 | 1 changed | quiet |
| 2026-12-07 | `remote/io.l3r/mcp` | 2026-12-06T015757222414 -> 2026-12-07T090217642114 | 2 changed | quiet |
| 2026-12-07 | `remote/dev.kitscout/kitscout` | 2026-12-06T230050693887 -> 2026-12-07T090213016153 | 1 changed | quiet |
| 2026-12-07 | `remote/com.jojapi/sms-verify` | 2026-12-06T140207311564 -> 2026-12-07T090212787792 | 1 changed | quiet |
| 2026-12-07 | `remote/com.dilutionscan/mcp` | 2026-12-06T230050129129 -> 2026-12-07T090213730396 | 1 changed | quiet |
| 2026-12-07 | `remote/com.cuberithm.mcp/rotospider-layout` | 2026-12-05T173413863663 -> 2026-12-07T090216273448 | 1 changed | quiet |
| 2026-12-07 | `remote/xyz.octio/octio` | 2026-12-06T140204720936 -> 2026-12-07T090204313760 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.sorzio/sorzio` | 2026-12-06T230033733747 -> 2026-12-07T090205250317 | 1 added | quiet |
| 2026-12-07 | `remote/io.github.Damien829/aipaygen` | 2026-12-06T015753247754 -> 2026-12-07T090208367922 | 1 changed | quiet |
| 2026-12-07 | `remote/studio.gradients/mcp` | 2026-12-06T230031512864 -> 2026-12-07T090203706607 | 1 changed | quiet |
| 2026-12-07 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-12-06T015741383541 -> 2026-12-07T090202880777 | 1 changed | quiet |
| 2026-12-07 | `remote/com.croisa/mcp` | 2026-12-06T140203117079 -> 2026-12-07T090203584897 | 3 changed | quiet |
| 2026-12-07 | `remote/io.github.qxxx5vyd77-byte/directors-lookbook` | 2026-12-06T230045548349 -> 2026-12-07T090204122881 | 1 changed | quiet |
| 2026-12-07 | `remote/com.visdenda/public` | 2026-12-06T230028964558 -> 2026-12-07T090202488814 | 9 changed, 1 added | quiet |
| 2026-12-07 | `remote/ca.ovh.vps.vps-e972671e/chrysalis` | 2026-12-06T015742261789 -> 2026-12-07T090203808078 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.TGS-checker/tracecheck` | 2026-12-05T173405939465 -> 2026-12-07T090201865854 | 3 changed | quiet |
| 2026-12-07 | `remote/com.theagentsindex/mcp` | 2026-12-06T230024710041 -> 2026-12-07T090202132538 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.solvettle/solvettle` | 2026-12-06T140157267177 -> 2026-12-07T090207029513 | 1 added | quiet |
| 2026-12-07 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-06T230016992227 -> 2026-12-07T090159295232 | 2 changed | quiet |
| 2026-12-07 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-06T015749993654 -> 2026-12-07T090200070841 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.QDThead/signal-lab` | 2026-12-06T230015794657 -> 2026-12-07T090157254502 | 1 changed | quiet |
| 2026-12-07 | `remote/ai.shorti/shorti` | 2026-12-06T140210442313 -> 2026-12-07T090157885160 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.inchwormz/iter0-mcp` | 2026-12-06T140157800826 -> 2026-12-07T090204215864 | 1 changed | quiet |
| 2026-12-07 | `remote/si.privatesuperintelligence/private-superintelligence` | 2026-12-06T015726990287 -> 2026-12-07T090155256103 | 7 changed | quiet |
| 2026-12-07 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-06T140156088058 -> 2026-12-07T090155477081 | 1 added | quiet |
| 2026-12-07 | `remote/com.multicinesortega/cartelera` | 2026-12-06T230005295419 -> 2026-12-07T090154521677 | 1 changed | quiet |
| 2026-12-07 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-06T230002818727 -> 2026-12-07T090153833642 | 4 changed | quiet |
| 2026-12-07 | `remote/com.toiseai/toise` | 2026-12-06T230001228788 -> 2026-12-07T090150007823 | 1 changed | quiet |
| 2026-12-07 | `remote/ai.switchapp/switch` | 2026-12-05T083203287266 -> 2026-12-07T090150969021 | 2 changed | quiet |
| 2026-12-07 | `remote/com.ortexo/mcp` | 2026-12-06T140127920120 -> 2026-12-07T090149079089 | 1 changed | quiet |
| 2026-12-07 | `remote/ai.robowrite/mcp` | 2026-12-06T230000533215 -> 2026-12-07T090149604519 | 9 changed, 6 added | quiet |
| 2026-12-07 | `remote/com.dispatchmath/mcp` | 2026-12-06T230037418777 -> 2026-12-07T090149908233 | 2 changed | quiet |
| 2026-12-07 | `remote/pro.aicut/aicut` | 2026-12-06T225951135010 -> 2026-12-07T090145428089 | 1 changed, 8 added | quiet |
| 2026-12-07 | `remote/io.github.dislop-ai/dislop` | 2026-12-06T140137614827 -> 2026-12-07T090149757256 | 5 changed | quiet |
| 2026-12-07 | `remote/dev.cloro/cloro` | 2026-12-05T173331002722 -> 2026-12-07T090146407256 | 1 changed | review |
| 2026-12-07 | `remote/io.github.Noetfield-Systems/mcp-foundry` | 2026-12-06T225949996787 -> 2026-12-07T090144222948 | 3 added | quiet |
| 2026-12-07 | `remote/com.exploreworldai.legal/novacopilot` | 2026-12-06T225950127274 -> 2026-12-07T090143907180 | 14 changed, 2 added, 2 removed (every tool) | quiet |
| 2026-12-07 | `remote/fr.ip73/ip73` | 2026-12-06T225946515226 -> 2026-12-07T090143333926 | 2 changed | quiet |
| 2026-12-07 | `remote/net.hotelrefund/price-tracker` | 2026-12-06T015702445686 -> 2026-12-07T090142264709 | 1 changed | quiet |
| 2026-12-07 | `remote/org.gamblemath/quant-lab` | 2026-12-06T140116780792 -> 2026-12-07T090142199124 | 4 changed | quiet |
| 2026-12-07 | `remote/com.citedindex/mcp` | 2026-12-06T230034625994 -> 2026-12-07T090145824340 | 2 changed | quiet |
| 2026-12-07 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-06T225943949444 -> 2026-12-07T090141622545 | 1 changed | quiet |
| 2026-12-07 | `remote/com.enhancedint/shesmydoglady` | 2026-12-06T140055627527 -> 2026-12-07T090140269934 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-06T140052189597 -> 2026-12-07T090139173245 | 3 changed | quiet |
| 2026-12-07 | `remote/com.daedalmap/world_factbook` | 2026-12-06T015648643566 -> 2026-12-07T090138623916 | 1 changed | quiet |
| 2026-12-07 | `remote/com.daedalmap/county-map` | 2026-12-06T015648684512 -> 2026-12-07T090138685835 | 2 changed | quiet |
| 2026-12-07 | `remote/io.github.whiteknightonhorse/apibase` | 2026-12-06T225927172261 -> 2026-12-07T090137718133 | 2 removed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 112692 substantive, 53427 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 402 | 340 | 62 | 0 |
| `hermoso.ai` | 329 | 328 | 1 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| 13088 other operators | 64899 | 60743 | 4023 | 133 |
