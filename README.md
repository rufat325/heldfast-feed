# MCP server tool changes

Last change observed 2026-12-14T04:02:51+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168692 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162355 readings of hosted servers that found their tools changed; 6026 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-14 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-13T085658100749 -> 2026-12-14T040257238495 | 6 changed (every tool) | quiet |
| 2026-12-14 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-13T085654010591 -> 2026-12-14T040246517251 | 1 changed | quiet |
| 2026-12-14 | `remote/ai.whatsupin/events` | 2026-12-12T015905939982 -> 2026-12-14T040228423870 | 7 changed | quiet |
| 2026-12-14 | `remote/com.thefomite/fomite` | 2026-12-13T085640869056 -> 2026-12-14T040222529433 | 1 changed | quiet |
| 2026-12-14 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-12T015857394498 -> 2026-12-14T040218066799 | 1 changed | quiet |
| 2026-12-14 | `remote/com.idosgames/platform` | 2026-12-12T201230929677 -> 2026-12-14T040223229865 | 1 changed | quiet |
| 2026-12-14 | `remote/com.phantompipe/phantom-pipe` | 2026-12-13T085616471445 -> 2026-12-14T040206648179 | 4 changed | quiet |
| 2026-12-14 | `remote/com.partstable/mcp` | 2026-12-13T085614753435 -> 2026-12-14T040159692015 | 1 changed | quiet |
| 2026-12-14 | `remote/com.patchmcp/patch` | 2026-12-12T015755539553 -> 2026-12-14T040154325416 | 7 changed | quiet |
| 2026-12-14 | `remote/xyz.octio/octio` | 2026-12-13T085610375058 -> 2026-12-14T040150867955 | 14 changed (every tool) | review |
| 2026-12-14 | `remote/io.outil/outil` | 2026-12-12T201218352702 -> 2026-12-14T040159268056 | 1 changed | quiet |
| 2026-12-14 | `remote/studio.gradients/mcp` | 2026-12-13T085610212489 -> 2026-12-14T040209711167 | 1 changed | quiet |
| 2026-12-14 | `remote/io.l3r/mcp` | 2026-12-12T201209010776 -> 2026-12-14T040152201520 | 2 changed | quiet |
| 2026-12-14 | `remote/io.kompare/search` | 2026-12-12T015823382439 -> 2026-12-14T040150404492 | 2 changed | quiet |
| 2026-12-14 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-12T201148606438 -> 2026-12-14T040149273876 | 3 changed | quiet |
| 2026-12-14 | `remote/com.jojapi/sms-verify` | 2026-12-13T085555811129 -> 2026-12-14T040144538994 | 1 changed | quiet |
| 2026-12-14 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-12T201147215932 -> 2026-12-14T040139669364 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.liad142/yedapo` | 2026-12-13T085545584583 -> 2026-12-14T040137825969 | 2 changed (every tool) | quiet |
| 2026-12-14 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-12T201148446449 -> 2026-12-14T040142848758 | 1 changed | quiet |
| 2026-12-14 | `remote/com.trackerhacker/mcp` | 2026-12-13T085544139030 -> 2026-12-14T040137152564 | 2 changed, 1 added | quiet |
| 2026-12-14 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-13T085558865311 -> 2026-12-14T040136140336 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.richardsolomou/praetorium` | 2026-12-13T085544947335 -> 2026-12-14T040135310398 | 4 changed | quiet |
| 2026-12-14 | `remote/com.radarbg/radar-tools` | 2026-12-13T085546104713 -> 2026-12-14T040137215520 | 822 changed, 100 added (every tool) | review |
| 2026-12-14 | `remote/io.github.bluetouff/polradar` | 2026-12-13T085544389505 -> 2026-12-14T040133116255 | 19 changed (every tool) | quiet |
| 2026-12-14 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-13T085555300009 -> 2026-12-14T040135835346 | 6 changed | review |
| 2026-12-14 | `remote/net.pendingdelete/mcp` | 2026-12-13T085542277861 -> 2026-12-14T040132545516 | 1 changed | quiet |
| 2026-12-14 | `remote/com.getmarsell/marsell` | 2026-12-13T085541097048 -> 2026-12-14T040131172931 | 2 changed | quiet |
| 2026-12-14 | `remote/co.deadbrands/arena` | 2026-12-13T085551912431 -> 2026-12-14T040133241650 | 15 changed, 13 added | quiet |
| 2026-12-14 | `remote/ai.loafy/loafy` | 2026-12-13T085540983580 -> 2026-12-14T040131814543 | 13 changed | quiet |
| 2026-12-14 | `remote/org.plantdatabases/askpulse` | 2026-12-12T201135761904 -> 2026-12-14T040133095338 | 3 added | quiet |
| 2026-12-14 | `remote/io.github.Capital-W-Holdings/us-property-parcel-real-estate-debt.2` | 2026-12-13T085538146917 -> 2026-12-14T040130490801 | 1 changed | quiet |
| 2026-12-14 | `remote/com.brofindai/brofindai` | 2026-12-12T201133140196 -> 2026-12-14T040130009161 | 1 changed | quiet |
| 2026-12-14 | `remote/co.esimcompare/travel-esim-prices` | 2026-12-12T201133762795 -> 2026-12-14T040130562059 | 2 changed | quiet |
| 2026-12-14 | `remote/xyz.apexfaucet/apex-x1` | 2026-12-12T201132431772 -> 2026-12-14T040129715526 | 1 changed, 3 added | review |
| 2026-12-14 | `remote/kr.xdata/xboss-mcp` | 2026-12-13T085541528541 -> 2026-12-14T040132786507 | 3 changed, 2 added, 10 removed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.3` | 2026-12-13T085532579349 -> 2026-12-14T040129644670 | 5 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso` | 2026-12-13T085533399755 -> 2026-12-14T040130260582 | 5 changed | quiet |
| 2026-12-14 | `remote/com.wiz-trip/wiztrip` | 2026-12-13T085532817118 -> 2026-12-14T040129297498 | 5 changed | quiet |
| 2026-12-14 | `remote/com.daedalmap/geocoding` | 2026-12-12T015708935352 -> 2026-12-14T040129222374 | 1 changed | quiet |
| 2026-12-14 | `remote/com.obriym-crm/mcp` | 2026-12-13T085554723613 -> 2026-12-14T040130353510 | 9 changed, 3 added | quiet |
| 2026-12-14 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-13T085554511441 -> 2026-12-14T040131445614 | 4 changed | quiet |
| 2026-12-14 | `remote/com.multicinesortega/cartelera` | 2026-12-13T085552564443 -> 2026-12-14T040130180472 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-13T085549633472 -> 2026-12-14T040127039284 | 74 changed, 5 removed | quiet |
| 2026-12-14 | `remote/io.github.magichourhq/magic-hour` | 2026-12-13T085549282751 -> 2026-12-14T040126736622 | 3 changed | quiet |
| 2026-12-14 | `remote/fr.ip73/ip73` | 2026-12-13T085548284524 -> 2026-12-14T040126481237 | 2 changed | quiet |
| 2026-12-14 | `remote/com.exploreworldai.legal/novacopilot` | 2026-12-12T201143291177 -> 2026-12-14T040127710092 | 16 changed, 1 added | review |
| 2026-12-14 | `remote/net.hotelrefund/price-tracker` | 2026-12-13T085546908046 -> 2026-12-14T040125605766 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-13T085546582364 -> 2026-12-14T040129500754 | 4 changed | quiet |
| 2026-12-14 | `remote/ai.vizoo/vizooai` | 2026-12-12T015716008215 -> 2026-12-14T040129984805 | 10 changed | quiet |
| 2026-12-14 | `remote/tax.terminal/filing` | 2026-12-12T201147113456 -> 2026-12-14T040124994724 | 3 changed (every tool) | quiet |
| 2026-12-14 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-13T085537270357 -> 2026-12-14T040128084731 | 1 changed | quiet |
| 2026-12-14 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-13T085538959408 -> 2026-12-14T040125308893 | 6 added | quiet |
| 2026-12-14 | `remote/de.wattklarheit/finanz-seo-x402` | 2026-12-13T085533453751 -> 2026-12-14T040123526871 | 1 added | quiet |
| 2026-12-14 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-13T085543371708 -> 2026-12-14T040124659041 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-13T085539857301 -> 2026-12-14T040122866048 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.5` | 2026-12-13T085539478402 -> 2026-12-14T040122106521 | 6 changed, 2 added | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-12T201141044755 -> 2026-12-14T040122532581 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-13T085546054592 -> 2026-12-14T040125374197 | 3 changed | quiet |
| 2026-12-14 | `remote/com.dcblueprint/data-centres` | 2026-12-12T201145146692 -> 2026-12-14T040123812446 | 2 changed | quiet |
| 2026-12-14 | `remote/ru.arckep/mcp` | 2026-12-12T201155278372 -> 2026-12-14T040127573714 | 7 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113700 substantive, 53657 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `hermoso.ai` | 449 | 448 | 1 | 0 |
| `revmesh2074.workers.dev` | 416 | 352 | 64 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 317 | 317 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65995 | 61310 | 4251 | 434 |
