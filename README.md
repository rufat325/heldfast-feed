# MCP server tool changes

Last change observed 2026-12-09T18:32:21+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168070 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161733 readings of hosted servers that found their tools changed; 5989 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-09 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-08T160224778125 -> 2026-12-09T183224776809 | 6 changed (every tool) | quiet |
| 2026-12-09 | `remote/best.opendata.x402/web-intelligence` | 2026-12-09T021155441720 -> 2026-12-09T183223278950 | 6 added, 301 removed | review |
| 2026-12-09 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-09T021141033559 -> 2026-12-09T183221480953 | 1 changed | quiet |
| 2026-12-09 | `remote/com.wintraits/wintraits` | 2026-12-08T024041121863 -> 2026-12-09T183222385726 | 25 changed, 1 added (every tool) | quiet |
| 2026-12-09 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-08T160203047593 -> 2026-12-09T183211750693 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-09T021135007968 -> 2026-12-09T183205359032 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-08T160158894414 -> 2026-12-09T183202012698 | 1 changed | quiet |
| 2026-12-09 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-08T160155716887 -> 2026-12-09T183157681647 | 15 changed (every tool) | quiet |
| 2026-12-09 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-08T160151194007 -> 2026-12-09T183153002039 | 15 changed (every tool) | quiet |
| 2026-12-09 | `remote/com.phantompipe/phantom-pipe` | 2026-12-08T160149741618 -> 2026-12-09T183151273229 | 1 changed | quiet |
| 2026-12-09 | `remote/xyz.octio/octio` | 2026-12-08T160049535152 -> 2026-12-09T183148399178 | 1 changed | quiet |
| 2026-12-09 | `remote/com.patchmcp/patch` | 2026-12-09T021125626832 -> 2026-12-09T183148039784 | 1 changed | quiet |
| 2026-12-09 | `remote/studio.gradients/mcp` | 2026-12-09T021126639566 -> 2026-12-09T183148315169 | 1 changed | quiet |
| 2026-12-09 | `remote/com.partstable/mcp` | 2026-12-09T021119803320 -> 2026-12-09T183149400157 | 1 changed | quiet |
| 2026-12-09 | `remote/io.outil/outil` | 2026-12-08T024004162002 -> 2026-12-09T183150036423 | 4 changed, 4 added | quiet |
| 2026-12-09 | `remote/com.croisa/mcp` | 2026-12-08T023910627802 -> 2026-12-09T183147675259 | 1 changed | review |
| 2026-12-09 | `remote/ca.ovh.vps.vps-e972671e/chrysalis` | 2026-12-09T021126927008 -> 2026-12-09T183147090410 | 1 changed | quiet |
| 2026-12-09 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-08T160048596015 -> 2026-12-09T183143305211 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.solvettle/solvettle` | 2026-12-07T090207029513 -> 2026-12-09T183147302977 | 1 changed, 1 added | quiet |
| 2026-12-09 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-09T021119777595 -> 2026-12-09T183136433028 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.corsur/swarm-tips` | 2026-12-07T090224788932 -> 2026-12-09T183137407346 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.QDThead/signal-lab` | 2026-12-07T090157254502 -> 2026-12-09T183135629559 | 2 added | quiet |
| 2026-12-09 | `remote/ai.shorti/shorti` | 2026-12-08T023907859935 -> 2026-12-09T183136390839 | 1 changed | quiet |
| 2026-12-09 | `remote/io.l3r/mcp` | 2026-12-09T021114596470 -> 2026-12-09T183131671632 | 18 changed | quiet |
| 2026-12-09 | `remote/io.kompare/search` | 2026-12-09T021119817205 -> 2026-12-09T183128987183 | 2 changed | quiet |
| 2026-12-09 | `remote/dev.workers.pomlabs.pom-data-api/ebay-sold-listings` | 2026-12-08T160039938380 -> 2026-12-09T183128052231 | 15 changed (every tool) | quiet |
| 2026-12-09 | `remote/dev.workers.pomlabs.pom-data-api/aliexpress-scraper` | 2026-12-08T160040148062 -> 2026-12-09T183127942571 | 15 changed (every tool) | quiet |
| 2026-12-09 | `remote/dev.kitscout/kitscout` | 2026-12-08T160128654954 -> 2026-12-09T183126323561 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.wobuliangren/pillowandparticles` | 2026-12-08T023904337279 -> 2026-12-09T183123577120 | 2 changed | quiet |
| 2026-12-09 | `remote/com.jojapi/sms-verify` | 2026-12-08T160127235012 -> 2026-12-09T183123343053 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.grzesir/botspot-trading` | 2026-12-08T023929083156 -> 2026-12-09T183119471148 | 2 changed | quiet |
| 2026-12-09 | `remote/com.obriym-crm/mcp` | 2026-12-09T021113128246 -> 2026-12-09T183122061551 | 3 changed, 1 added | quiet |
| 2026-12-09 | `remote/io.github.qxxx5vyd77-byte/directors-lookbook` | 2026-12-07T090204122881 -> 2026-12-09T183114848114 | 1 changed | quiet |
| 2026-12-09 | `remote/com.multicinesortega/cartelera` | 2026-12-09T021112916672 -> 2026-12-09T183114353176 | 1 changed | quiet |
| 2026-12-09 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-08T160110853636 -> 2026-12-09T183109578906 | 1 added | quiet |
| 2026-12-09 | `remote/com.sonarconnections/sonar-connections` | 2026-12-08T160035629917 -> 2026-12-09T183110095788 | 1 changed | quiet |
| 2026-12-09 | `remote/il.co.taseli/taseli` | 2026-12-09T021111448325 -> 2026-12-09T183107112270 | 1 changed | quiet |
| 2026-12-09 | `remote/com.toiseai/toise` | 2026-12-09T021113224550 -> 2026-12-09T183109602037 | 67 changed | quiet |
| 2026-12-09 | `remote/ai.switchapp/switch` | 2026-12-09T021111493229 -> 2026-12-09T183107547233 | 1 changed | quiet |
| 2026-12-09 | `remote/com.getstandbyhome/be-ready-uk` | 2026-12-09T021058455091 -> 2026-12-09T183106666470 | 1 changed | quiet |
| 2026-12-09 | `remote/com.martcp/martcp` | 2026-12-08T023905587656 -> 2026-12-09T183101945406 | 1 changed | quiet |
| 2026-12-09 | `remote/com.vidreno/mcp` | 2026-12-09T021039635930 -> 2026-12-09T183101286931 | 2 changed | quiet |
| 2026-12-09 | `remote/fun.trnch/trnch` | 2026-12-07T090131776674 -> 2026-12-09T183059613647 | 3 changed | quiet |
| 2026-12-09 | `remote/com.trendtemplate/templates` | 2026-12-08T160056491146 -> 2026-12-09T183100074868 | 2 changed | quiet |
| 2026-12-09 | `remote/com.trackerhacker/mcp` | 2026-12-09T021038822013 -> 2026-12-09T183059980928 | 3 changed | quiet |
| 2026-12-09 | `remote/com.ortexo/mcp` | 2026-12-09T021106810052 -> 2026-12-09T183101111781 | 2 changed | quiet |
| 2026-12-09 | `remote/com.status-social/status-social` | 2026-12-08T023859384155 -> 2026-12-09T183055639878 | 8 changed | quiet |
| 2026-12-09 | `remote/app.seatsherpa/rides` | 2026-12-08T160052905696 -> 2026-12-09T183056736381 | 5 changed | quiet |
| 2026-12-09 | `remote/com.radarbg/radar-tools` | 2026-12-09T021038922478 -> 2026-12-09T183056909364 | 341 changed, 144 added (every tool) | review |
| 2026-12-09 | `remote/com.enhancedint/es-luxury` | 2026-12-08T160101035513 -> 2026-12-09T183054319842 | 2 changed | quiet |
| 2026-12-09 | `remote/uz.b2bmarket/marketplace` | 2026-12-07T090139259060 -> 2026-12-09T183055562322 | 15 changed, 2 added | quiet |
| 2026-12-09 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-08T160034034554 -> 2026-12-09T183100046417 | 74 changed, 5 added | quiet |
| 2026-12-09 | `remote/io.github.richardsolomou/praetorium` | 2026-12-09T021037519544 -> 2026-12-09T183056487989 | 2 changed | quiet |
| 2026-12-09 | `remote/io.github.Noetfield-Systems/mcp-foundry` | 2026-12-08T023856864196 -> 2026-12-09T183049073514 | 11 changed | quiet |
| 2026-12-09 | `remote/dev.workers.pomlabs.pom-data-api/trustpilot-reviews-scraper` | 2026-12-08T160045960307 -> 2026-12-09T183050122102 | 15 changed (every tool) | quiet |
| 2026-12-09 | `remote/dev.workers.pomlabs.pom-data-api/mercadolivre-coupon-checker` | 2026-12-08T160042342798 -> 2026-12-09T183048863785 | 15 changed (every tool) | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso.7` | 2026-12-09T021050250507 -> 2026-12-09T183048736192 | 4 changed | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso.1` | 2026-12-09T021053726404 -> 2026-12-09T183051865265 | 5 changed, 6 added | quiet |
| 2026-12-09 | `remote/io.github.bluetouff/polradar` | 2026-12-08T023852967797 -> 2026-12-09T183049843629 | 2 changed | quiet |
| 2026-12-09 | `remote/domains.audit/appraisal` | 2026-12-07T090135893578 -> 2026-12-09T183049091107 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113214 substantive, 53522 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 406 | 344 | 62 | 0 |
| `hermoso.ai` | 381 | 380 | 1 | 0 |
| `socialloop.ai` | 311 | 311 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65457 | 60906 | 4118 | 433 |
