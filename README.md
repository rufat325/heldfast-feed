# MCP server tool changes

Last change observed 2026-12-10T09:05:30+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168202 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161865 readings of hosted servers that found their tools changed; 5997 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-10 | `remote/io.github.dimabalony/whentofly` | 2026-12-08T024042578038 -> 2026-12-10T090534953704 | 1 changed | quiet |
| 2026-12-10 | `remote/com.thefomite/fomite` | 2026-12-09T021132654326 -> 2026-12-10T090532977152 | 1 changed | quiet |
| 2026-12-10 | `remote/com.idosgames/platform` | 2026-12-09T021135692751 -> 2026-12-10T090539079720 | 1 changed, 4 added | quiet |
| 2026-12-10 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-09T183211750693 -> 2026-12-10T090529168225 | 1 changed | quiet |
| 2026-12-10 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-09T183202012698 -> 2026-12-10T090523738365 | 1 changed, 1 added | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-09T183157681647 -> 2026-12-10T090517288093 | 4 changed | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-09T183153002039 -> 2026-12-10T090513618642 | 4 changed | quiet |
| 2026-12-10 | `remote/com.professorotter/activities` | 2026-12-08T024016295113 -> 2026-12-10T090517635747 | 3 changed | quiet |
| 2026-12-10 | `remote/com.thewellnesslondon/mcp` | 2026-12-08T160049957536 -> 2026-12-10T090510869948 | 2 added | quiet |
| 2026-12-10 | `remote/com.phantompipe/phantom-pipe` | 2026-12-09T183151273229 -> 2026-12-10T090512444987 | 8 added | quiet |
| 2026-12-10 | `remote/io.outil/outil` | 2026-12-09T183150036423 -> 2026-12-10T090515564525 | 9 changed, 2 added | quiet |
| 2026-12-10 | `remote/com.patchmcp/patch` | 2026-12-09T183148039784 -> 2026-12-10T090510347924 | 1 changed | quiet |
| 2026-12-10 | `remote/io.l3r/mcp` | 2026-12-09T183131671632 -> 2026-12-10T090506653226 | 49 changed (every tool) | quiet |
| 2026-12-10 | `remote/io.github.donofdebt/ouncescout` | 2026-12-08T160144642468 -> 2026-12-10T090506998448 | 1 changed | quiet |
| 2026-12-10 | `remote/io.kompare/search` | 2026-12-09T183128987183 -> 2026-12-10T090507473099 | 2 changed | quiet |
| 2026-12-10 | `remote/dev.kitscout/kitscout` | 2026-12-09T183126323561 -> 2026-12-10T090505300564 | 4 changed (every tool) | quiet |
| 2026-12-10 | `remote/com.jojapi/sms-verify` | 2026-12-09T183123343053 -> 2026-12-10T090504979847 | 1 changed | quiet |
| 2026-12-10 | `remote/studio.gradients/mcp` | 2026-12-09T183148315169 -> 2026-12-10T090506411801 | 1 changed | quiet |
| 2026-12-10 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-12-09T021125460672 -> 2026-12-10T090505279206 | 1 changed | quiet |
| 2026-12-10 | `remote/com.croisa/mcp` | 2026-12-09T183147675259 -> 2026-12-10T090505934234 | 1 changed | quiet |
| 2026-12-10 | `remote/ca.ovh.vps.vps-e972671e/chrysalis` | 2026-12-09T183147090410 -> 2026-12-10T090506995519 | 2 changed | quiet |
| 2026-12-10 | `remote/io.github.Damien829/aipaygen` | 2026-12-09T021103306315 -> 2026-12-10T090503202458 | 1 changed | quiet |
| 2026-12-10 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-09T021123079615 -> 2026-12-10T090500289265 | 1 changed | quiet |
| 2026-12-10 | `remote/pl.kiedysport/sport` | 2026-12-08T160120861126 -> 2026-12-10T090458276057 | 1 changed | quiet |
| 2026-12-10 | `remote/io.github.solvettle/solvettle` | 2026-12-09T183147302977 -> 2026-12-10T090508187775 | 1 changed, 4 added | quiet |
| 2026-12-10 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-09T183136433028 -> 2026-12-10T090457110623 | 1 changed | quiet |
| 2026-12-10 | `remote/io.github.QDThead/signal-lab` | 2026-12-09T183135629559 -> 2026-12-10T090455883013 | 2 removed | quiet |
| 2026-12-10 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-09T021103114869 -> 2026-12-10T090457943943 | 2 changed | quiet |
| 2026-12-10 | `remote/io.github.liad142/yedapo` | 2026-12-09T021040646300 -> 2026-12-10T090454839968 | 2 changed (every tool) | quiet |
| 2026-12-10 | `remote/com.vidreno/mcp` | 2026-12-09T183101286931 -> 2026-12-10T090453998126 | 3 changed | quiet |
| 2026-12-10 | `remote/com.trendtemplate/templates` | 2026-12-09T183100074868 -> 2026-12-10T090453418384 | 2 changed | quiet |
| 2026-12-10 | `remote/com.trackerhacker/mcp` | 2026-12-09T183059980928 -> 2026-12-10T090453106478 | 2 changed, 1 added | review |
| 2026-12-10 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-09T021117554118 -> 2026-12-10T090454254756 | 6 changed | review |
| 2026-12-10 | `remote/app.seatsherpa/rides` | 2026-12-09T183056736381 -> 2026-12-10T090452989872 | 5 changed | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/ebay-sold-listings` | 2026-12-09T183128052231 -> 2026-12-10T090451956545 | 4 changed | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/aliexpress-scraper` | 2026-12-09T183127942571 -> 2026-12-10T090452903974 | 4 changed | quiet |
| 2026-12-10 | `remote/com.radarbg/radar-tools` | 2026-12-09T183056909364 -> 2026-12-10T090453743537 | 15 changed, 35 added, 4 removed | review |
| 2026-12-10 | `remote/io.github.richardsolomou/praetorium` | 2026-12-09T183056487989 -> 2026-12-10T090452241309 | 1 changed | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/trustpilot-reviews-scraper` | 2026-12-09T183050122102 -> 2026-12-10T090449664902 | 4 changed | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/mercadolivre-coupon-checker` | 2026-12-09T183048863785 -> 2026-12-10T090449801592 | 4 changed | quiet |
| 2026-12-10 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-09T183109578906 -> 2026-12-10T090449998114 | 2 added | quiet |
| 2026-12-10 | `remote/dev.workers.pomlabs.pom-data-api/pomlabs-social-data` | 2026-12-09T183049456722 -> 2026-12-10T090449276979 | 4 changed | quiet |
| 2026-12-10 | `remote/io.github.bluetouff/polradar` | 2026-12-09T183049843629 -> 2026-12-10T090448519953 | 3 changed | quiet |
| 2026-12-10 | `remote/com.ksaworks/goldcoach` | 2026-12-08T160115646608 -> 2026-12-10T090452423195 | 2 changed | quiet |
| 2026-12-10 | `remote/org.georgiacommons/georgia-commons` | 2026-12-09T183041977820 -> 2026-12-10T090444932616 | 2 changed | quiet |
| 2026-12-10 | `remote/net.pendingdelete/mcp` | 2026-12-09T183045075479 -> 2026-12-10T090444117952 | 1 changed | quiet |
| 2026-12-10 | `remote/com.budgetpixel/mcp` | 2026-12-08T023845817889 -> 2026-12-10T090440387259 | 1 changed | review |
| 2026-12-10 | `remote/co.deadbrands/arena` | 2026-12-09T183044070173 -> 2026-12-10T090442328752 | 7 changed, 8 added | quiet |
| 2026-12-10 | `remote/ai.loafy/loafy` | 2026-12-09T183042691640 -> 2026-12-10T090442802912 | 1 changed | quiet |
| 2026-12-10 | `remote/io.github.beneb89/changegamer` | 2026-12-08T160101009934 -> 2026-12-10T090441922538 | 1 changed | quiet |
| 2026-12-10 | `remote/com.obriym-crm/mcp` | 2026-12-09T183122061551 -> 2026-12-10T090446637843 | 2 changed, 2 added | quiet |
| 2026-12-10 | `remote/app.launchfiles/launchfiles` | 2026-12-08T160031285021 -> 2026-12-10T090439484095 | 5 changed, 1 removed | quiet |
| 2026-12-10 | `remote/io.github.Capital-W-Holdings/us-property-parcel-real-estate-debt.2` | 2026-12-09T183038199814 -> 2026-12-10T090438049203 | 1 changed | quiet |
| 2026-12-10 | `remote/co.esimcompare/travel-esim-prices` | 2026-12-09T183038396413 -> 2026-12-10T090438014536 | 2 changed | quiet |
| 2026-12-10 | `remote/org.plantdatabases/askpulse` | 2026-12-09T021026794486 -> 2026-12-10T090439236148 | 2 changed | quiet |
| 2026-12-10 | `remote/kr.xdata/xboss-mcp` | 2026-12-09T183040570741 -> 2026-12-10T090438859931 | 58 changed, 1 added | quiet |
| 2026-12-10 | `remote/io.github.hermoso-ai/hermoso.3` | 2026-12-09T183036885595 -> 2026-12-10T090436497606 | 6 changed | quiet |
| 2026-12-10 | `remote/io.github.hermoso-ai/hermoso` | 2026-12-09T183036986708 -> 2026-12-10T090436852033 | 6 changed | quiet |
| 2026-12-10 | `remote/com.wiz-trip/wiztrip` | 2026-12-09T183035739935 -> 2026-12-10T090435772996 | 5 changed | quiet |
| 2026-12-10 | `remote/com.daedalmap/geocoding` | 2026-12-09T183036485096 -> 2026-12-10T090436158964 | 2 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113322 substantive, 53546 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `revmesh2074.workers.dev` | 408 | 346 | 62 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `hermoso.ai` | 395 | 394 | 1 | 0 |
| `socialloop.ai` | 312 | 312 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65572 | 60997 | 4142 | 433 |
