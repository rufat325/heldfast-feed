# MCP server tool changes

Last change observed 2026-12-11T06:14:00+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168319 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161982 readings of hosted servers that found their tools changed; 6004 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-11 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-09T183224776809 -> 2026-12-11T061405805550 | 6 changed (every tool) | quiet |
| 2026-12-11 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-09T183221480953 -> 2026-12-11T061401292766 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.dimabalony/whentofly` | 2026-12-10T090534953704 -> 2026-12-11T061358473541 | 1 changed | quiet |
| 2026-12-11 | `remote/com.patchmcp/patch` | 2026-12-10T090510347924 -> 2026-12-11T061355763149 | 6 changed | quiet |
| 2026-12-11 | `remote/xyz.octio/octio` | 2026-12-09T183148399178 -> 2026-12-11T061355520828 | 2 changed | quiet |
| 2026-12-11 | `remote/ai.whatsupin/events` | 2026-12-09T021139621571 -> 2026-12-11T061353445030 | 7 changed | quiet |
| 2026-12-11 | `remote/studio.gradients/mcp` | 2026-12-10T090506411801 -> 2026-12-11T061354859769 | 1 changed | quiet |
| 2026-12-11 | `remote/com.thefomite/fomite` | 2026-12-10T090532977152 -> 2026-12-11T061353509160 | 1 changed | quiet |
| 2026-12-11 | `remote/com.croisa/mcp` | 2026-12-10T090505934234 -> 2026-12-11T061350470386 | 4 changed, 2 added | review |
| 2026-12-11 | `remote/com.stunlist/stunlist` | 2026-12-09T021130753324 -> 2026-12-11T061348163650 | 2 changed | quiet |
| 2026-12-11 | `remote/com.idosgames/platform` | 2026-12-10T090539079720 -> 2026-12-11T061353321680 | 1 changed | quiet |
| 2026-12-11 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-09T021126904616 -> 2026-12-11T061350101555 | 3 changed, 2 added | quiet |
| 2026-12-11 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-10T090529168225 -> 2026-12-11T061348183711 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-09T183205359032 -> 2026-12-11T061351860492 | 4 changed, 1 added | quiet |
| 2026-12-11 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-10T090523738365 -> 2026-12-11T061345280433 | 5 changed, 1 removed | quiet |
| 2026-12-11 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-10T090500289265 -> 2026-12-11T061344561149 | 1 changed | quiet |
| 2026-12-11 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-09T183143305211 -> 2026-12-11T061344286110 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.solvettle/solvettle` | 2026-12-10T090508187775 -> 2026-12-11T061347397802 | 18 removed | quiet |
| 2026-12-11 | `remote/dev.workers.pomlabs.pom-data-api/shopee-brazil-scraper` | 2026-12-10T090517288093 -> 2026-12-11T061342630032 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-10T090457110623 -> 2026-12-11T061344400194 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.liad142/yedapo` | 2026-12-10T090454839968 -> 2026-12-11T061341366628 | 2 changed (every tool) | quiet |
| 2026-12-11 | `remote/io.github.QDThead/signal-lab` | 2026-12-10T090455883013 -> 2026-12-11T061342091081 | 1 changed, 1 added | quiet |
| 2026-12-11 | `remote/io.deeplead/deeplead` | 2026-12-09T021039469598 -> 2026-12-11T061339833769 | 2 changed | quiet |
| 2026-12-11 | `remote/dev.workers.pomlabs.pom-data-api/amazon-reviews-deep` | 2026-12-10T090513618642 -> 2026-12-11T061340087577 | 1 changed | quiet |
| 2026-12-11 | `remote/com.vidreno/mcp` | 2026-12-10T090453998126 -> 2026-12-11T061340763875 | 1 changed | quiet |
| 2026-12-11 | `remote/com.trendtemplate/templates` | 2026-12-10T090453418384 -> 2026-12-11T061338580737 | 2 changed | quiet |
| 2026-12-11 | `remote/com.trackerhacker/mcp` | 2026-12-10T090453106478 -> 2026-12-11T061337996231 | 4 changed, 1 added | quiet |
| 2026-12-11 | `remote/com.radar-cnpj/radar-cnpj` | 2026-12-09T021117429299 -> 2026-12-11T061340240093 | 5 changed | quiet |
| 2026-12-11 | `remote/com.phantompipe/phantom-pipe` | 2026-12-10T090512444987 -> 2026-12-11T061340217360 | 1 changed | quiet |
| 2026-12-11 | `remote/dev.workers.pomlabs.pom-data-api/ebay-sold-listings` | 2026-12-10T090451956545 -> 2026-12-11T061338297148 | 1 changed | quiet |
| 2026-12-11 | `remote/com.partstable/mcp` | 2026-12-09T183149400157 -> 2026-12-11T061338870939 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-10T090411478343 -> 2026-12-11T061333741812 | 3 changed | quiet |
| 2026-12-11 | `remote/dev.workers.pomlabs.pom-data-api/aliexpress-scraper` | 2026-12-10T090452903974 -> 2026-12-11T061335842297 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.PascalSun/talk2geo` | 2026-12-09T183042585867 -> 2026-12-11T061333973590 | 3 changed, 11 added, 3 removed | quiet |
| 2026-12-11 | `remote/com.shipshapedata/shipshape-data` | 2026-12-10T090410421467 -> 2026-12-11T061333245003 | 1 changed | quiet |
| 2026-12-11 | `remote/com.obriym-crm/mcp` | 2026-12-10T090446637843 -> 2026-12-11T061335498906 | 5 changed, 14 added | quiet |
| 2026-12-11 | `remote/tax.terminal/filing` | 2026-12-09T021104154474 -> 2026-12-11T061331963743 | 2 changed | quiet |
| 2026-12-11 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-10T090409873748 -> 2026-12-11T061332160370 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.Trav-Flo/traverse-marktdaten` | 2026-12-09T183027132242 -> 2026-12-11T061331017094 | 1 changed, 1 added | quiet |
| 2026-12-11 | `remote/com.sfxmint/sounds` | 2026-12-09T183032177363 -> 2026-12-11T061332409994 | 1 changed | quiet |
| 2026-12-11 | `remote/io.outil/outil` | 2026-12-10T090515564525 -> 2026-12-11T061343210872 | 12 changed | quiet |
| 2026-12-11 | `remote/com.radarbg/radar-tools` | 2026-12-10T090453743537 -> 2026-12-11T061337386274 | 25 changed, 66 added | review |
| 2026-12-11 | `remote/com.jojapi/product-barcode-api` | 2026-12-10T090408464224 -> 2026-12-11T061331992774 | 1 changed | quiet |
| 2026-12-11 | `remote/app.sallim/korea-realty` | 2026-12-09T021039051038 -> 2026-12-11T061335400976 | 2 changed | quiet |
| 2026-12-11 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-10T090409331872 -> 2026-12-11T061331267805 | 1 added | review |
| 2026-12-11 | `remote/de.wattklarheit/finanz-seo-x402` | 2026-12-10T090406956850 -> 2026-12-11T061329852089 | 1 added | quiet |
| 2026-12-11 | `remote/com.multicinesortega/cartelera` | 2026-12-10T090459128878 -> 2026-12-11T061335034503 | 1 changed | quiet |
| 2026-12-11 | `remote/com.dcblueprint/data-centres` | 2026-12-10T090406961351 -> 2026-12-11T061330226693 | 3 changed | quiet |
| 2026-12-11 | `remote/com.cooperemail/cooper-email` | 2026-12-09T183019346698 -> 2026-12-11T061328806579 | 2 changed, 1 added | quiet |
| 2026-12-11 | `remote/io.github.richardsolomou/praetorium` | 2026-12-10T090452241309 -> 2026-12-11T061335564086 | 12 changed | quiet |
| 2026-12-11 | `remote/io.climbcast/climbcast` | 2026-12-09T183020386401 -> 2026-12-11T061328665010 | 3 changed | quiet |
| 2026-12-11 | `remote/app.chopit/chopit` | 2026-12-10T090405252299 -> 2026-12-11T061328937323 | 8 changed | quiet |
| 2026-12-11 | `remote/dev.workers.pomlabs.pom-data-api/trustpilot-reviews-scraper` | 2026-12-10T090449664902 -> 2026-12-11T061329632793 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.abenassi/argentina-data` | 2026-12-10T090404612594 -> 2026-12-11T061328431784 | 6 changed | quiet |
| 2026-12-11 | `remote/io.github.donofdebt/ouncescout` | 2026-12-10T090506998448 -> 2026-12-11T061327340520 | 1 added | quiet |
| 2026-12-11 | `remote/io.github.corsur/swarm-tips` | 2026-12-09T183137407346 -> 2026-12-11T061329009299 | 1 changed | quiet |
| 2026-12-11 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-10T090433778569 -> 2026-12-11T061327498896 | 4 changed | quiet |
| 2026-12-11 | `remote/dev.workers.pomlabs.pom-data-api/mercadolivre-coupon-checker` | 2026-12-10T090449801592 -> 2026-12-11T061326276927 | 1 changed | quiet |
| 2026-12-11 | `remote/com.usehyperodds/mcp` | 2026-12-10T090402088418 -> 2026-12-11T061325564543 | 4 added | quiet |
| 2026-12-11 | `remote/io.github.evolutionlabs-dev/signal-bureau` | 2026-12-09T021053281137 -> 2026-12-11T061323985206 | 3 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113416 substantive, 53569 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `revmesh2074.workers.dev` | 410 | 348 | 62 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `hermoso.ai` | 395 | 394 | 1 | 0 |
| `socialloop.ai` | 313 | 313 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65686 | 61088 | 4165 | 433 |
