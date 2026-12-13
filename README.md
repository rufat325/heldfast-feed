# MCP server tool changes

Last change observed 2026-12-13T08:56:54+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168605 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162268 readings of hosted servers that found their tools changed; 6018 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-13 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-12T201239224408 -> 2026-12-13T085658100749 | 6 changed (every tool) | quiet |
| 2026-12-13 | `remote/io.github.dimabalony/whentofly` | 2026-12-12T201234700600 -> 2026-12-13T085653644368 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-12T201235045411 -> 2026-12-13T085654010591 | 1 changed | quiet |
| 2026-12-13 | `remote/com.thefomite/fomite` | 2026-12-12T201231664563 -> 2026-12-13T085640869056 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-12T201223200609 -> 2026-12-13T085626457015 | 1 changed, 1 added | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-11T061342630032 -> 2026-12-13T085623697591 | 2 added | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-11T061340087577 -> 2026-12-13T085619895521 | 2 added | quiet |
| 2026-12-13 | `remote/com.phantompipe/phantom-pipe` | 2026-12-12T201213380419 -> 2026-12-13T085616471445 | 1 changed | quiet |
| 2026-12-13 | `remote/com.partstable/mcp` | 2026-12-12T015836463904 -> 2026-12-13T085614753435 | 1 changed | quiet |
| 2026-12-13 | `remote/com.thewellnesslondon/mcp` | 2026-12-12T201149206161 -> 2026-12-13T085610384201 | 1 changed | quiet |
| 2026-12-13 | `remote/xyz.octio/octio` | 2026-12-12T015754692202 -> 2026-12-13T085610375058 | 3 changed, 1 removed | quiet |
| 2026-12-13 | `remote/studio.gradients/mcp` | 2026-12-12T201148198586 -> 2026-12-13T085610212489 | 1 changed | quiet |
| 2026-12-13 | `remote/com.croisa/mcp` | 2026-12-12T015752627048 -> 2026-12-13T085608149535 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-12T201147313368 -> 2026-12-13T085558865311 | 1 changed | quiet |
| 2026-12-13 | `remote/dev.kitscout/kitscout` | 2026-12-12T201203867499 -> 2026-12-13T085557678523 | 1 changed | quiet |
| 2026-12-13 | `remote/com.jojapi/sms-verify` | 2026-12-12T201204187553 -> 2026-12-13T085555811129 | 3 changed (every tool) | quiet |
| 2026-12-13 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-12T201146513452 -> 2026-12-13T085555300009 | 6 changed | review |
| 2026-12-13 | `remote/io.github.grzesir/botspot-trading` | 2026-12-12T015810653164 -> 2026-12-13T085555916752 | 3 changed | quiet |
| 2026-12-13 | `remote/io.github.Damien829/aipaygen` | 2026-12-12T201200460776 -> 2026-12-13T085552377650 | 1 changed | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/ebay-sold-listings` | 2026-12-11T061338297148 -> 2026-12-13T085550666354 | 2 added | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/aliexpress-scraper` | 2026-12-11T061335842297 -> 2026-12-13T085550602579 | 2 added | quiet |
| 2026-12-13 | `remote/com.radar-cnpj/radar-cnpj` | 2026-12-11T061340240093 -> 2026-12-13T085553524722 | 1 changed | quiet |
| 2026-12-13 | `remote/com.obriym-crm/mcp` | 2026-12-12T201146899851 -> 2026-12-13T085554723613 | 3 changed, 18 added | quiet |
| 2026-12-13 | `remote/com.multicinesortega/cartelera` | 2026-12-12T201147488989 -> 2026-12-13T085552564443 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-12T015742228518 -> 2026-12-13T085554511441 | 4 changed | quiet |
| 2026-12-13 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-12T201144274301 -> 2026-12-13T085549633472 | 74 changed | quiet |
| 2026-12-13 | `remote/io.github.magichourhq/magic-hour` | 2026-12-12T015727386759 -> 2026-12-13T085549282751 | 1 changed | quiet |
| 2026-12-13 | `remote/fr.ip73/ip73` | 2026-12-12T201142846308 -> 2026-12-13T085548284524 | 2 changed | quiet |
| 2026-12-13 | `remote/net.hotelrefund/price-tracker` | 2026-12-12T015725374449 -> 2026-12-13T085546908046 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.liad142/yedapo` | 2026-12-12T015721969104 -> 2026-12-13T085545584583 | 2 changed (every tool) | quiet |
| 2026-12-13 | `remote/com.trendtemplate/templates` | 2026-12-12T201138500503 -> 2026-12-13T085544649567 | 2 changed | quiet |
| 2026-12-13 | `remote/com.trackerhacker/mcp` | 2026-12-12T201138228808 -> 2026-12-13T085544139030 | 4 changed | quiet |
| 2026-12-13 | `remote/pl.kiedysport/sport` | 2026-12-12T201157267586 -> 2026-12-13T085548933386 | 3 changed | quiet |
| 2026-12-13 | `remote/io.github.richardsolomou/praetorium` | 2026-12-12T201139664317 -> 2026-12-13T085544947335 | 1 changed | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/trustpilot-reviews-scraper` | 2026-12-11T061329632793 -> 2026-12-13T085542646712 | 2 added | quiet |
| 2026-12-13 | `remote/com.radarbg/radar-tools` | 2026-12-12T201140185290 -> 2026-12-13T085546104713 | 13 changed, 57 added | quiet |
| 2026-12-13 | `remote/app.seatsherpa/rides` | 2026-12-12T201138582450 -> 2026-12-13T085543833153 | 5 changed | quiet |
| 2026-12-13 | `remote/net.pendingdelete/mcp` | 2026-12-12T201135912696 -> 2026-12-13T085542277861 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.bluetouff/polradar` | 2026-12-12T201138679298 -> 2026-12-13T085544389505 | 1 changed | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/pomlabs-social-data` | 2026-12-11T061324749042 -> 2026-12-13T085542360786 | 2 added | quiet |
| 2026-12-13 | `remote/dev.workers.pomlabs.pom-data-api/mercadolivre-coupon-checker` | 2026-12-11T061326276927 -> 2026-12-13T085542469652 | 2 added | quiet |
| 2026-12-13 | `remote/co.deadbrands/arena` | 2026-12-12T201135040543 -> 2026-12-13T085551912431 | 4 changed, 2 added | quiet |
| 2026-12-13 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-12T201141497024 -> 2026-12-13T085546054592 | 1 changed, 4 added | quiet |
| 2026-12-13 | `remote/io.github.agenticsettleio/agent-market` | 2026-12-12T201137205221 -> 2026-12-13T085541728284 | 2 changed | quiet |
| 2026-12-13 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-12T201155637535 -> 2026-12-13T085545450484 | 2 added | quiet |
| 2026-12-13 | `remote/com.enhancedint/shesmydoglady` | 2026-12-12T201142341496 -> 2026-12-13T085543321642 | 2 changed | quiet |
| 2026-12-13 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-12T201141653336 -> 2026-12-13T085543371708 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.whiteknightonhorse/apibase` | 2026-12-12T015724764735 -> 2026-12-13T085539033011 | 12 removed | quiet |
| 2026-12-13 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-12T201141004766 -> 2026-12-13T085539857301 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.hermoso-ai/hermoso.5` | 2026-12-12T201140865118 -> 2026-12-13T085539478402 | 1 changed, 6 added | quiet |
| 2026-12-13 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-12T015714795283 -> 2026-12-13T085546582364 | 4 changed | quiet |
| 2026-12-13 | `remote/uk.firstmention.api/automaton` | 2026-12-12T201142045952 -> 2026-12-13T085539578623 | 5 changed, 1 added | quiet |
| 2026-12-13 | `remote/com.getmarsell/marsell` | 2026-12-12T015711505559 -> 2026-12-13T085541097048 | 4 changed | quiet |
| 2026-12-13 | `remote/ai.loafy/loafy` | 2026-12-12T015713597237 -> 2026-12-13T085540983580 | 1 changed | quiet |
| 2026-12-13 | `remote/io.github.Capital-W-Holdings/us-property-parcel-real-estate-debt.2` | 2026-12-12T015710541771 -> 2026-12-13T085538146917 | 1 changed | quiet |
| 2026-12-13 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-12T015712376066 -> 2026-12-13T085537270357 | 1 changed | quiet |
| 2026-12-13 | `remote/com.enhancedint/es-luxury` | 2026-12-12T201149220231 -> 2026-12-13T085539293282 | 2 changed | quiet |
| 2026-12-13 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-12T201147789092 -> 2026-12-13T085538959408 | 1 added | quiet |
| 2026-12-13 | `remote/io.github.hermoso-ai/hermoso.3` | 2026-12-12T201132541680 -> 2026-12-13T085532579349 | 1 changed, 4 added | quiet |
| 2026-12-13 | `remote/io.github.hermoso-ai/hermoso` | 2026-12-12T201132725101 -> 2026-12-13T085533399755 | 1 changed, 4 added | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113632 substantive, 53638 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `hermoso.ai` | 435 | 434 | 1 | 0 |
| `revmesh2074.workers.dev` | 414 | 350 | 64 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 316 | 316 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65925 | 61259 | 4232 | 434 |
