# MCP server tool changes

Last change observed 2026-12-12T20:12:33+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168523 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162186 readings of hosted servers that found their tools changed; 6017 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-12 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-12T015915644685 -> 2026-12-12T201239224408 | 6 changed (every tool) | quiet |
| 2026-12-12 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-12T015913402018 -> 2026-12-12T201235045411 | 1 changed, 3 added | quiet |
| 2026-12-12 | `remote/io.github.dimabalony/whentofly` | 2026-12-12T015908357172 -> 2026-12-12T201234700600 | 1 changed | quiet |
| 2026-12-12 | `remote/com.thefomite/fomite` | 2026-12-12T015901466555 -> 2026-12-12T201231664563 | 1 changed | quiet |
| 2026-12-12 | `remote/com.idosgames/platform` | 2026-12-11T061353321680 -> 2026-12-12T201230929677 | 2 changed | quiet |
| 2026-12-12 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-12T015848137433 -> 2026-12-12T201223200609 | 1 changed, 2 added | quiet |
| 2026-12-12 | `remote/io.outil/outil` | 2026-12-12T015837655779 -> 2026-12-12T201218352702 | 22 changed, 4 added | quiet |
| 2026-12-12 | `remote/com.phantompipe/phantom-pipe` | 2026-12-12T015836674545 -> 2026-12-12T201213380419 | 2 changed, 1 added | quiet |
| 2026-12-12 | `remote/io.l3r/mcp` | 2026-12-12T015823558456 -> 2026-12-12T201209010776 | 2 changed | quiet |
| 2026-12-12 | `remote/dev.kitscout/kitscout` | 2026-12-11T061322067386 -> 2026-12-12T201203867499 | 1 changed | quiet |
| 2026-12-12 | `remote/com.jojapi/sms-verify` | 2026-12-11T061322774940 -> 2026-12-12T201204187553 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.Damien829/aipaygen` | 2026-12-10T090503202458 -> 2026-12-12T201200460776 | 1 added, 1 removed | quiet |
| 2026-12-12 | `remote/pl.kiedysport/sport` | 2026-12-12T015802079185 -> 2026-12-12T201157267586 | 1 changed | quiet |
| 2026-12-12 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-10T090457943943 -> 2026-12-12T201156088652 | 2 changed | quiet |
| 2026-12-12 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-11T061314636264 -> 2026-12-12T201155637535 | 2 added | quiet |
| 2026-12-12 | `remote/io.github.beneb89/changegamer` | 2026-12-10T090441922538 -> 2026-12-12T201150692944 | 1 changed | quiet |
| 2026-12-12 | `remote/com.thewellnesslondon/mcp` | 2026-12-10T090510869948 -> 2026-12-12T201149206161 | 1 changed | quiet |
| 2026-12-12 | `remote/studio.gradients/mcp` | 2026-12-12T015754139282 -> 2026-12-12T201148198586 | 1 changed | quiet |
| 2026-12-12 | `remote/com.enhancedint/es-luxury` | 2026-12-12T015748061566 -> 2026-12-12T201149220231 | 2 changed | quiet |
| 2026-12-12 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-12T015748432433 -> 2026-12-12T201148446449 | 1 changed | quiet |
| 2026-12-12 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-12T015746371685 -> 2026-12-12T201147215932 | 1 changed | quiet |
| 2026-12-12 | `remote/com.shipshapedata/shipshape-data` | 2026-12-11T061333245003 -> 2026-12-12T201148357095 | 1 changed | quiet |
| 2026-12-12 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-12T015752362929 -> 2026-12-12T201148606438 | 4 changed | quiet |
| 2026-12-12 | `remote/tax.terminal/filing` | 2026-12-11T061331963743 -> 2026-12-12T201147113456 | 1 changed | quiet |
| 2026-12-12 | `remote/ru.arckep/mcp` | 2026-12-12T015734979702 -> 2026-12-12T201155278372 | 1 changed, 7 added | quiet |
| 2026-12-12 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-12T015742903956 -> 2026-12-12T201147313368 | 1 changed | quiet |
| 2026-12-12 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-12T015742297867 -> 2026-12-12T201146513452 | 18 changed, 1 added | review |
| 2026-12-12 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-12T015711001696 -> 2026-12-12T201147789092 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.7` | 2026-12-12T015729983688 -> 2026-12-12T201145725284 | 10 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.6` | 2026-12-12T015725385594 -> 2026-12-12T201145500251 | 8 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.1` | 2026-12-12T015729685204 -> 2026-12-12T201145946355 | 17 changed | quiet |
| 2026-12-12 | `remote/de.wattklarheit/finanz-seo-x402` | 2026-12-11T061329852089 -> 2026-12-12T201144821723 | 1 changed, 1 added | quiet |
| 2026-12-12 | `remote/com.x402toolshop/tools` | 2026-12-12T015724087418 -> 2026-12-12T201144704347 | 1 changed | quiet |
| 2026-12-12 | `remote/com.obriym-crm/mcp` | 2026-12-11T061335498906 -> 2026-12-12T201146899851 | 2 changed | quiet |
| 2026-12-12 | `remote/com.multicinesortega/cartelera` | 2026-12-12T015741266224 -> 2026-12-12T201147488989 | 1 changed | quiet |
| 2026-12-12 | `remote/org.polyform/polyform` | 2026-12-12T015724654582 -> 2026-12-12T201146359978 | 51 added | review |
| 2026-12-12 | `remote/jp.cloneai.ai/agent-hub` | 2026-12-12T015724861223 -> 2026-12-12T201146428268 | 2 changed | quiet |
| 2026-12-12 | `remote/io.sslip.2-29-135-242/radar-agent-tools` | 2026-12-12T015725735054 -> 2026-12-12T201146574995 | 18 changed, 63 added | quiet |
| 2026-12-12 | `remote/io.climbcast/climbcast` | 2026-12-12T015703742751 -> 2026-12-12T201144566660 | 3 changed | quiet |
| 2026-12-12 | `remote/com.toiseai/toise` | 2026-12-12T015740305135 -> 2026-12-12T201145332701 | 18 changed, 1 added | quiet |
| 2026-12-12 | `remote/com.padawanconsulting/agentstall` | 2026-12-12T015723558710 -> 2026-12-12T201144798353 | 1 added | quiet |
| 2026-12-12 | `remote/com.doseedo/doseedo` | 2026-12-12T015722741481 -> 2026-12-12T201143814421 | 1 changed | quiet |
| 2026-12-12 | `remote/com.dcblueprint/data-centres` | 2026-12-11T061330226693 -> 2026-12-12T201145146692 | 2 changed | quiet |
| 2026-12-12 | `remote/com.cooperemail/cooper-email` | 2026-12-12T015707376649 -> 2026-12-12T201144431212 | 24 changed | quiet |
| 2026-12-12 | `remote/com.cazimedia.agentnative/government-public-open-data-datasets-federal-state-city-statistics-census-records-police-education-schools` | 2026-12-12T015723566251 -> 2026-12-12T201145869453 | 2 changed | quiet |
| 2026-12-12 | `remote/app.flaim/mcp` | 2026-12-10T090413053561 -> 2026-12-12T201143934431 | 1 changed | quiet |
| 2026-12-12 | `remote/tl.aura/aura` | 2026-12-12T015701119430 -> 2026-12-12T201144916476 | 23 changed (every tool) | quiet |
| 2026-12-12 | `remote/com.ortexo/mcp` | 2026-12-12T015730521794 -> 2026-12-12T201144156375 | 4 changed | quiet |
| 2026-12-12 | `remote/app.chopit/chopit` | 2026-12-12T015703917529 -> 2026-12-12T201144362996 | 12 changed | quiet |
| 2026-12-12 | `remote/ai.robowrite/mcp` | 2026-12-11T061318067317 -> 2026-12-12T201144578025 | 92 changed (every tool) | quiet |
| 2026-12-12 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-12T015734014973 -> 2026-12-12T201144274301 | 74 changed | quiet |
| 2026-12-12 | `remote/fr.ip73/ip73` | 2026-12-12T015726421964 -> 2026-12-12T201142846308 | 2 changed | quiet |
| 2026-12-12 | `remote/com.exploreworldai.legal/novacopilot` | 2026-12-12T015730382965 -> 2026-12-12T201143291177 | 16 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.9` | 2026-12-12T015705071270 -> 2026-12-12T201141642239 | 8 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-12T015725144554 -> 2026-12-12T201141004766 | 6 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.2` | 2026-12-12T015706968861 -> 2026-12-12T201141154720 | 17 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-12T015723722122 -> 2026-12-12T201141044755 | 8 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso-social-media-manager` | 2026-12-12T015705147885 -> 2026-12-12T201141980188 | 10 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso-ai-ad-generator` | 2026-12-12T015704470663 -> 2026-12-12T201141698416 | 12 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-12T015726609917 -> 2026-12-12T201141497024 | 8 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113572 substantive, 53616 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `hermoso.ai` | 423 | 422 | 1 | 0 |
| `revmesh2074.workers.dev` | 414 | 350 | 64 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 315 | 315 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65856 | 61212 | 4210 | 434 |
