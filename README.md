# MCP server tool changes

Last change observed 2026-12-08T02:40:52+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

167657 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161320 readings of hosted servers that found their tools changed; 5962 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-08 | `remote/com.vibedgames/platform` | 2026-12-06T140237515371 -> 2026-12-08T024101764990 | 3 added, 3 removed | quiet |
| 2026-12-08 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-06T230129663371 -> 2026-12-08T024058094684 | 6 changed (every tool) | quiet |
| 2026-12-08 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-06T140234573582 -> 2026-12-08T024048868468 | 1 changed | quiet |
| 2026-12-08 | `remote/com.wintraits/wintraits` | 2026-12-07T090303647848 -> 2026-12-08T024041121863 | 4 changed | quiet |
| 2026-12-08 | `remote/io.github.dimabalony/whentofly` | 2026-12-07T090303659980 -> 2026-12-08T024042578038 | 1 changed | quiet |
| 2026-12-08 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-07T090303558770 -> 2026-12-08T024041118906 | 1 changed | quiet |
| 2026-12-08 | `remote/ai.whatsupin/events` | 2026-12-06T140230349390 -> 2026-12-08T024039529027 | 7 changed | quiet |
| 2026-12-08 | `remote/com.thefomite/fomite` | 2026-12-07T090253476661 -> 2026-12-08T024031479324 | 1 changed | quiet |
| 2026-12-08 | `remote/com.idosgames/platform` | 2026-12-06T230114619884 -> 2026-12-08T024034279118 | 2 changed | quiet |
| 2026-12-08 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-06T140223059458 -> 2026-12-08T024024192875 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.SidneyBissoli/senado-br-mcp-cloudflare` | 2026-12-06T140221084032 -> 2026-12-08T024024013705 | 2 changed | quiet |
| 2026-12-08 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-07T090241959210 -> 2026-12-08T024019702346 | 1 changed | quiet |
| 2026-12-08 | `remote/com.professorotter/activities` | 2026-12-06T230106106388 -> 2026-12-08T024016295113 | 18 changed | quiet |
| 2026-12-08 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-06T230105450927 -> 2026-12-08T024016133807 | 1 added | quiet |
| 2026-12-08 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-06T230105198563 -> 2026-12-08T024007583595 | 1 added | quiet |
| 2026-12-08 | `remote/com.phantompipe/phantom-pipe` | 2026-12-06T230104070030 -> 2026-12-08T024000152932 | 3 added | quiet |
| 2026-12-08 | `remote/com.oylist/oylist` | 2026-12-06T015804542058 -> 2026-12-08T023959652274 | 29 changed (every tool) | quiet |
| 2026-12-08 | `remote/io.outil/outil` | 2026-12-06T230103038646 -> 2026-12-08T024004162002 | 19 changed, 2 added | quiet |
| 2026-12-08 | `remote/network.moonbeam.next/api-onesource-io` | 2026-12-06T230059867420 -> 2026-12-08T023955957592 | 1 added, 1 removed | quiet |
| 2026-12-08 | `remote/me.miow/miow` | 2026-12-07T090227358412 -> 2026-12-08T023955228627 | 19 changed | quiet |
| 2026-12-08 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-07T090119551425 -> 2026-12-08T023942426880 | 3 changed | quiet |
| 2026-12-08 | `remote/com.ticketfairy/ticket-fairy-public-events` | 2026-12-06T230019418585 -> 2026-12-08T023941059449 | 1 changed | quiet |
| 2026-12-08 | `remote/cc.thecolony/mcp-server` | 2026-12-06T015711597857 -> 2026-12-08T023941298205 | 6 changed, 2 added | quiet |
| 2026-12-08 | `remote/app.floot.via-router/via-gateway` | 2026-12-06T230015190633 -> 2026-12-08T023940799698 | 2 changed | review |
| 2026-12-08 | `remote/ai.vizoo/vizooai` | 2026-12-07T090118721077 -> 2026-12-08T023943234122 | 1 changed | quiet |
| 2026-12-08 | `remote/vip.siteflow/uk-commercial-location` | 2026-12-07T090116530109 -> 2026-12-08T023938997329 | 4 added | quiet |
| 2026-12-08 | `remote/com.shipshapedata/shipshape-data` | 2026-12-06T140143997052 -> 2026-12-08T023939140232 | 1 changed | quiet |
| 2026-12-08 | `remote/now.salesjobs/mcp` | 2026-12-06T230005390828 -> 2026-12-08T023938244403 | 1 changed | quiet |
| 2026-12-08 | `remote/io.l3r/mcp` | 2026-12-07T090217642114 -> 2026-12-08T023941809863 | 5 changed, 1 added | quiet |
| 2026-12-08 | `remote/io.github.cnghockey/sats4ai` | 2026-12-07T090114929523 -> 2026-12-08T023937753702 | 3 changed | quiet |
| 2026-12-08 | `remote/com.sfxmint/sounds` | 2026-12-07T090114092089 -> 2026-12-08T023937851540 | 1 added | quiet |
| 2026-12-08 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-07T090114921285 -> 2026-12-08T023937728658 | 1 changed | quiet |
| 2026-12-08 | `remote/tax.terminal/filing` | 2026-12-07T090111220602 -> 2026-12-08T023935271154 | 1 changed | quiet |
| 2026-12-08 | `remote/md.mostlyright/datasets` | 2026-12-06T140134338446 -> 2026-12-08T023934356135 | 1 added | quiet |
| 2026-12-08 | `remote/io.kompare/search` | 2026-12-06T230052242292 -> 2026-12-08T023940923674 | 4 changed (every tool) | quiet |
| 2026-12-08 | `remote/io.github.Trav-Flo/traverse-marktdaten` | 2026-12-06T230012496663 -> 2026-12-08T023933602447 | 1 changed | quiet |
| 2026-12-08 | `remote/com.dilutionscan/mcp` | 2026-12-07T090213730396 -> 2026-12-08T023934949051 | 1 changed | quiet |
| 2026-12-08 | `remote/io.github.torsviklabs/contraptify` | 2026-12-06T230048698443 -> 2026-12-08T023930572020 | 4 changed, 1 added | quiet |
| 2026-12-08 | `remote/io.github.grzesir/botspot-trading` | 2026-12-06T140204261863 -> 2026-12-08T023929083156 | 9 changed | quiet |
| 2026-12-08 | `remote/io.github.Damien829/aipaygen` | 2026-12-07T090208367922 -> 2026-12-08T023926109901 | 1 added, 98 removed | quiet |
| 2026-12-08 | `remote/pl.kiedysport/sport` | 2026-12-06T140200926085 -> 2026-12-08T023925315041 | 2 changed | quiet |
| 2026-12-08 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-07T090200070841 -> 2026-12-08T023923578724 | 2 changed | quiet |
| 2026-12-08 | `remote/now.farout/experiences` | 2026-12-06T225943520233 -> 2026-12-08T023923500998 | 1 changed | quiet |
| 2026-12-08 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-07T090108564725 -> 2026-12-08T023930608800 | 1 changed, 4 added | quiet |
| 2026-12-08 | `remote/de.wattklarheit/finanz-seo-x402` | 2026-12-06T140117497597 -> 2026-12-08T023921580381 | 1 added | review |
| 2026-12-08 | `remote/com.estrelie/estrelie` | 2026-12-06T225943634262 -> 2026-12-08T023921258771 | 3 changed | quiet |
| 2026-12-08 | `remote/io.climbcast/climbcast` | 2026-12-07T090104819294 -> 2026-12-08T023919722633 | 2 changed | quiet |
| 2026-12-08 | `remote/com.dcblueprint/data-centres` | 2026-12-06T140113394335 -> 2026-12-08T023921640358 | 3 changed | quiet |
| 2026-12-08 | `remote/com.cooperemail/cooper-email` | 2026-12-06T140105711388 -> 2026-12-08T023919484983 | 21 changed, 1 added | quiet |
| 2026-12-08 | `remote/app.chopit/chopit` | 2026-12-07T090104743166 -> 2026-12-08T023920153305 | 6 changed | quiet |
| 2026-12-08 | `remote/io.github.GoodTurnStudio/all` | 2026-12-06T015746768272 -> 2026-12-08T023921471114 | 2 changed, 11 added | quiet |
| 2026-12-08 | `remote/com.getstandbyhome/be-ready-uk` | 2026-12-06T015747282115 -> 2026-12-08T023920106928 | 6 changed (every tool) | quiet |
| 2026-12-08 | `remote/com.enhancedint/enhanced-intelligence` | 2026-12-07T090104478712 -> 2026-12-08T023918294517 | 1 changed | quiet |
| 2026-12-08 | `remote/tl.aura/aura` | 2026-12-07T090104296877 -> 2026-12-08T023919402008 | 2 changed | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso-social-media-manager` | 2026-12-06T225935825377 -> 2026-12-08T023915573943 | 3 changed | quiet |
| 2026-12-08 | `remote/io.github.abenassi/argentina-data` | 2026-12-06T140048833370 -> 2026-12-08T023917787560 | 1 changed | quiet |
| 2026-12-08 | `remote/com.pipeyield/search-term-review` | 2026-12-06T015636291265 -> 2026-12-08T023916658562 | 2 removed | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso.9` | 2026-12-06T225934776643 -> 2026-12-08T023914420901 | 1 added | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso.2` | 2026-12-06T225934975617 -> 2026-12-08T023914862175 | 17 changed, 1 added | quiet |
| 2026-12-08 | `remote/io.github.hermoso-ai/hermoso-ai-ad-generator` | 2026-12-06T225934701841 -> 2026-12-08T023915016699 | 2 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 112869 substantive, 53454 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 404 | 342 | 62 | 0 |
| `hermoso.ai` | 343 | 342 | 1 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65087 | 60904 | 4050 | 133 |
