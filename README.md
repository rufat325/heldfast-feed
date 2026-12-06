# MCP server tool changes

Last change observed 2026-12-06T01:58:23+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

166877 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 160540 readings of hosted servers that found their tools changed; 5920 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-06 | `remote/com.menloinsurance/mcp` | 2026-12-04T013736387427 -> 2026-12-06T015829501768 | 3 changed | quiet |
| 2026-12-06 | `remote/com.avectic/pa-logiq` | 2026-12-05T173453401805 -> 2026-12-06T015824201749 | 1 changed, 1 added | quiet |
| 2026-12-06 | `remote/io.github.dimabalony/whentofly` | 2026-12-05T083457521102 -> 2026-12-06T015820645747 | 1 changed | quiet |
| 2026-12-06 | `remote/com.wintraits/wintraits` | 2026-12-04T233827224265 -> 2026-12-06T015819675733 | 2 added | quiet |
| 2026-12-06 | `remote/ai.whatsupin/events` | 2026-12-05T173446592280 -> 2026-12-06T015818710534 | 1 changed | quiet |
| 2026-12-06 | `remote/xyz.urbangametheory/urban-game-theory` | 2026-12-04T114242039433 -> 2026-12-06T015818162324 | 2 changed | quiet |
| 2026-12-06 | `remote/ai.tooldirectory/catalog` | 2026-12-04T114207741906 -> 2026-12-06T015814471541 | 2 changed | quiet |
| 2026-12-06 | `remote/com.thefomite/fomite` | 2026-12-05T083441177549 -> 2026-12-06T015814042862 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.tanod/docs` | 2026-12-05T083437316150 -> 2026-12-06T015815096576 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.tanod/tanod` | 2026-12-05T173442599912 -> 2026-12-06T015814621248 | 13 changed | quiet |
| 2026-12-06 | `remote/ai.swapwire/contractor-licenses` | 2026-12-04T114132970818 -> 2026-12-06T015812314185 | 1 changed | quiet |
| 2026-12-06 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-05T173434109319 -> 2026-12-06T015809198028 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-04T113920331663 -> 2026-12-06T015805958865 | 9 changed (every tool) | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/linkedin-full-profile` | 2026-12-04T233737464951 -> 2026-12-06T015805773921 | 6 changed (every tool) | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/linkedin-company-scraper` | 2026-12-04T233737385223 -> 2026-12-06T015805795101 | 6 changed (every tool) | quiet |
| 2026-12-06 | `remote/com.professorotter/activities` | 2026-12-04T113931999793 -> 2026-12-06T015806622101 | 14 changed, 6 added | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-05T173429706578 -> 2026-12-06T015805479881 | 13 changed (every tool) | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-04T113919435565 -> 2026-12-06T015805058646 | 9 changed (every tool) | quiet |
| 2026-12-06 | `remote/com.phantompipe/phantom-pipe` | 2026-12-05T173428512019 -> 2026-12-06T015805205760 | 12 added | review |
| 2026-12-06 | `remote/com.oylist/oylist` | 2026-12-04T233727770953 -> 2026-12-06T015804542058 | 3 added | quiet |
| 2026-12-06 | `remote/com.owlchart/owlchart` | 2026-12-04T113850190450 -> 2026-12-06T015804664458 | 1 added | quiet |
| 2026-12-06 | `remote/network.moonbeam.next/api-onesource-io` | 2026-12-04T140239430252 -> 2026-12-06T015803861658 | 1 added, 1 removed | quiet |
| 2026-12-06 | `remote/com.raiselens/raise-lens` | 2026-12-05T173418045091 -> 2026-12-06T015758895442 | 2 changed | quiet |
| 2026-12-06 | `remote/io.l3r/mcp` | 2026-12-05T173415120078 -> 2026-12-06T015757222414 | 4 changed | quiet |
| 2026-12-06 | `remote/com.madecheck/madecheck` | 2026-12-05T083405792568 -> 2026-12-06T015757632162 | 1 added | quiet |
| 2026-12-06 | `remote/io.github.Damien829/aipaygen` | 2026-12-05T173409945607 -> 2026-12-06T015753247754 | 79 changed | quiet |
| 2026-12-06 | `remote/dev.tatastu/proof` | 2026-12-04T013553951787 -> 2026-12-06T015753715154 | 8 changed, 6 added, 2 removed (every tool) | quiet |
| 2026-12-06 | `remote/ai.llpro/records` | 2026-12-04T013549605714 -> 2026-12-06T015752189456 | 2 changed | quiet |
| 2026-12-06 | `remote/ai.llpro/legal` | 2026-12-04T013550181910 -> 2026-12-06T015751761725 | 2 changed | quiet |
| 2026-12-06 | `remote/io.github.EzeAlfaro/legible-check` | 2026-12-04T013547200225 -> 2026-12-06T015750621886 | 3 added | quiet |
| 2026-12-06 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-05T083352812902 -> 2026-12-06T015749993654 | 2 changed | quiet |
| 2026-12-06 | `remote/io.github.GoodTurnStudio/all` | 2026-12-04T113124847617 -> 2026-12-06T015746768272 | 2 changed, 2 added | quiet |
| 2026-12-06 | `remote/com.getstandbyhome/be-ready-uk` | 2026-12-05T173359217371 -> 2026-12-06T015747282115 | 2 changed, 4 added, 3 removed (every tool) | quiet |
| 2026-12-06 | `remote/com.exchangerebel/exchangerebel` | 2026-12-04T112952420889 -> 2026-12-06T015745487056 | 4 changed | quiet |
| 2026-12-06 | `remote/io.github.sorzio/sorzio` | 2026-12-05T173414060923 -> 2026-12-06T015744944930 | 1 changed | quiet |
| 2026-12-06 | `remote/studio.gradients/mcp` | 2026-12-05T173412996214 -> 2026-12-06T015744868538 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-12-05T083257188482 -> 2026-12-06T015741383541 | 1 changed | quiet |
| 2026-12-06 | `remote/com.checkneatly/neatly` | 2026-12-04T112801353874 -> 2026-12-06T015741191287 | 2 changed | quiet |
| 2026-12-06 | `remote/ca.ovh.vps.vps-e972671e/chrysalis` | 2026-12-05T173410334426 -> 2026-12-06T015742261789 | 2 added | quiet |
| 2026-12-06 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-05T173404666354 -> 2026-12-06T015738028942 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.tanod/web` | 2026-12-05T173404155607 -> 2026-12-06T015737265652 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.tanod/text` | 2026-12-05T173403439970 -> 2026-12-06T015737171686 | 5 changed | quiet |
| 2026-12-06 | `remote/dev.tanod/security` | 2026-12-05T173403171432 -> 2026-12-06T015737614336 | 1 changed | quiet |
| 2026-12-06 | `remote/com.vectorstreamsystems/mbestudio` | 2026-12-05T083237959734 -> 2026-12-06T015735606679 | 2 changed | quiet |
| 2026-12-06 | `remote/com.softwiro/templates` | 2026-12-04T233829634283 -> 2026-12-06T015733374167 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-05T173358579525 -> 2026-12-06T015732192937 | 1 changed | quiet |
| 2026-12-06 | `remote/io.bodywise/mcp` | 2026-12-04T233557602746 -> 2026-12-06T015740262956 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.QDThead/signal-lab` | 2026-12-04T140246004328 -> 2026-12-06T015731064794 | 1 changed | quiet |
| 2026-12-06 | `remote/com.socalpitch/socal-pitch` | 2026-12-04T114458603799 -> 2026-12-06T015733536411 | 1 added | quiet |
| 2026-12-06 | `remote/com.smarterdividends/dividends` | 2026-12-05T173357540547 -> 2026-12-06T015732238998 | 4 changed | quiet |
| 2026-12-06 | `remote/io.shiptrail/shiptrail` | 2026-12-04T114430197505 -> 2026-12-06T015730210116 | 1 changed | quiet |
| 2026-12-06 | `remote/io.github.liad142/yedapo` | 2026-12-05T083257009712 -> 2026-12-06T015730527903 | 2 changed (every tool) | quiet |
| 2026-12-06 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-05T173354735582 -> 2026-12-06T015729260011 | 6 changed | review |
| 2026-12-06 | `remote/com.moedux/financas` | 2026-12-05T173439922815 -> 2026-12-06T015728592951 | 3 added | review |
| 2026-12-06 | `remote/si.privatesuperintelligence/private-superintelligence` | 2026-12-04T013447366443 -> 2026-12-06T015726990287 | 3 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/reclame-aqui-scraper` | 2026-12-04T114213296130 -> 2026-12-06T015726145032 | 9 changed (every tool) | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/google-maps-business-leads` | 2026-12-05T173351401293 -> 2026-12-06T015725775269 | 13 changed (every tool) | quiet |
| 2026-12-06 | `remote/com.biggervs/biggervs` | 2026-12-04T233553585840 -> 2026-12-06T015729197150 | 1 changed | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/glassdoor-reviews-scraper` | 2026-12-04T233808353413 -> 2026-12-06T015725545264 | 6 changed (every tool) | quiet |
| 2026-12-06 | `remote/dev.workers.pomlabs.pom-data-api/ebay-sold-listings` | 2026-12-04T114212963561 -> 2026-12-06T015725185469 | 9 changed (every tool) | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 112201 substantive, 53343 that changed only numbers (a catalogue counter ticking, a date), 1333 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 605 | 605 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 397 | 336 | 61 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| `socialloop.ai` | 304 | 304 | 0 | 0 |
| 13088 other operators | 64355 | 60282 | 3941 | 132 |
