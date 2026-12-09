# MCP server tool changes

Last change observed 2026-12-09T02:11:42+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

167932 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 161595 readings of hosted servers that found their tools changed; 5981 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-09 | `remote/best.opendata.x402/web-intelligence` | 2026-12-08T160230002587 -> 2026-12-09T021155441720 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-08T160221354225 -> 2026-12-09T021141033559 | 1 changed | quiet |
| 2026-12-09 | `remote/ai.whatsupin/events` | 2026-12-08T024039529027 -> 2026-12-09T021139621571 | 7 changed | quiet |
| 2026-12-09 | `remote/com.thefomite/fomite` | 2026-12-08T024031479324 -> 2026-12-09T021132654326 | 1 changed | quiet |
| 2026-12-09 | `remote/com.stunlist/stunlist` | 2026-12-08T160206444211 -> 2026-12-09T021130753324 | 3 added | quiet |
| 2026-12-09 | `remote/com.patchmcp/patch` | 2026-12-08T023911442856 -> 2026-12-09T021125626832 | 3 changed | quiet |
| 2026-12-09 | `remote/com.idosgames/platform` | 2026-12-08T024034279118 -> 2026-12-09T021135692751 | 1 changed | quiet |
| 2026-12-09 | `remote/studio.gradients/mcp` | 2026-12-08T160049924419 -> 2026-12-09T021126639566 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-08T160203085040 -> 2026-12-09T021135007968 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-12-08T023911092927 -> 2026-12-09T021125460672 | 1 changed | quiet |
| 2026-12-09 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-08T160050231007 -> 2026-12-09T021126904616 | 2 changed | quiet |
| 2026-12-09 | `remote/ca.ovh.vps.vps-e972671e/chrysalis` | 2026-12-08T160050028960 -> 2026-12-09T021126927008 | 1 changed, 1 added | quiet |
| 2026-12-09 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-08T023909366763 -> 2026-12-09T021123079615 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-08T160045233518 -> 2026-12-09T021119777595 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-08T023942426880 -> 2026-12-09T021121580075 | 2 changed | quiet |
| 2026-12-09 | `remote/ai.vizoo/vizooai` | 2026-12-08T160034809914 -> 2026-12-09T021121720509 | 1 changed | quiet |
| 2026-12-09 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-08T160044280207 -> 2026-12-09T021117554118 | 6 changed | review |
| 2026-12-09 | `remote/com.radar-cnpj/radar-cnpj` | 2026-12-08T023906948566 -> 2026-12-09T021117429299 | 1 changed | quiet |
| 2026-12-09 | `remote/com.partstable/mcp` | 2026-12-07T090237187968 -> 2026-12-09T021119803320 | 1 changed | quiet |
| 2026-12-09 | `remote/com.oylist/oylist` | 2026-12-08T023959652274 -> 2026-12-09T021119827189 | 4 changed | quiet |
| 2026-12-09 | `remote/com.obriym-crm/mcp` | 2026-12-08T160037502033 -> 2026-12-09T021113128246 | 9 changed, 13 added | quiet |
| 2026-12-09 | `remote/com.multicinesortega/cartelera` | 2026-12-08T160036584965 -> 2026-12-09T021112916672 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-08T023902131546 -> 2026-12-09T021115676050 | 4 changed | quiet |
| 2026-12-09 | `remote/io.github.PascalSun/talk2geo` | 2026-12-08T160032797897 -> 2026-12-09T021119808772 | 2 added | quiet |
| 2026-12-09 | `remote/il.co.taseli/taseli.1` | 2026-12-08T160030912468 -> 2026-12-09T021114832802 | 2 changed | quiet |
| 2026-12-09 | `remote/com.toiseai/toise` | 2026-12-08T160036774239 -> 2026-12-09T021113224550 | 81 changed (every tool) | quiet |
| 2026-12-09 | `remote/il.co.taseli/taseli` | 2026-12-08T160035175806 -> 2026-12-09T021111448325 | 2 changed | quiet |
| 2026-12-09 | `remote/io.l3r/mcp` | 2026-12-08T160132727512 -> 2026-12-09T021114596470 | 2 changed | quiet |
| 2026-12-09 | `remote/io.kompare/search` | 2026-12-08T160132493589 -> 2026-12-09T021119817205 | 2 changed | quiet |
| 2026-12-09 | `remote/ai.switchapp/switch` | 2026-12-08T023859349704 -> 2026-12-09T021111493229 | 2 changed | quiet |
| 2026-12-09 | `remote/ai.robowrite/mcp` | 2026-12-08T160033695790 -> 2026-12-09T021110328566 | 1 changed | quiet |
| 2026-12-09 | `remote/now.salesjobs/mcp` | 2026-12-08T160028514882 -> 2026-12-09T021108645834 | 2 added | review |
| 2026-12-09 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-08T023937728658 -> 2026-12-09T021109464181 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.sigaihealth/ocean` | 2026-12-07T090111926463 -> 2026-12-09T021107683081 | 1 changed | quiet |
| 2026-12-09 | `remote/com.ortexo/mcp` | 2026-12-08T160033498410 -> 2026-12-09T021106810052 | 2 changed | quiet |
| 2026-12-09 | `remote/tax.terminal/filing` | 2026-12-08T160026100249 -> 2026-12-09T021104154474 | 2 changed | quiet |
| 2026-12-09 | `remote/ai.iceshore/iceshore` | 2026-12-08T160025122503 -> 2026-12-09T021103780529 | 2 changed | quiet |
| 2026-12-09 | `remote/io.github.magichourhq/magic-hour` | 2026-12-08T023857116981 -> 2026-12-09T021103132528 | 7 changed, 1 added | quiet |
| 2026-12-09 | `remote/io.github.Damien829/aipaygen` | 2026-12-08T023926109901 -> 2026-12-09T021103306315 | 13 changed | quiet |
| 2026-12-09 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-08T023923578724 -> 2026-12-09T021103114869 | 2 changed | quiet |
| 2026-12-09 | `remote/pro.aicut/aicut` | 2026-12-08T160031214770 -> 2026-12-09T021059727086 | 2 changed | quiet |
| 2026-12-09 | `remote/now.farout/experiences` | 2026-12-08T160020984143 -> 2026-12-09T021059273868 | 1 changed, 3 added | quiet |
| 2026-12-09 | `remote/fr.ip73/ip73` | 2026-12-08T160026972532 -> 2026-12-09T021056969956 | 2 changed | quiet |
| 2026-12-09 | `remote/com.getstandbyhome/be-ready-uk` | 2026-12-08T160111125673 -> 2026-12-09T021058455091 | 3 changed | quiet |
| 2026-12-09 | `remote/com.exploreworldai.legal/novacopilot` | 2026-12-08T023854770442 -> 2026-12-09T021100209818 | 16 changed, 1 added (every tool) | quiet |
| 2026-12-09 | `remote/net.hotelrefund/price-tracker` | 2026-12-08T023853428784 -> 2026-12-09T021055896836 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.PascalSun/agenticgeomate` | 2026-12-08T160026439345 -> 2026-12-09T021059680385 | 2 added | quiet |
| 2026-12-09 | `remote/io.climbcast/climbcast` | 2026-12-08T023919722633 -> 2026-12-09T021057300250 | 3 changed | quiet |
| 2026-12-09 | `remote/au.com.getneatly/neatly` | 2026-12-08T160025449413 -> 2026-12-09T021057049965 | 3 changed | quiet |
| 2026-12-09 | `remote/com.checkneatly/neatly` | 2026-12-08T160101391148 -> 2026-12-09T021056275564 | 3 changed | quiet |
| 2026-12-09 | `remote/com.buyopenshop/open-shop` | 2026-12-08T160015721163 -> 2026-12-09T021054754734 | 1 changed | quiet |
| 2026-12-09 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-08T160019758298 -> 2026-12-09T021055233764 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-08T160014975914 -> 2026-12-09T021054396319 | 4 changed | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-08T023846718123 -> 2026-12-09T021054040688 | 1 changed | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-08T160015164047 -> 2026-12-09T021055102550 | 3 changed | quiet |
| 2026-12-09 | `remote/io.github.abenassi/argentina-data` | 2026-12-08T160016604818 -> 2026-12-09T021055313641 | 2 changed | quiet |
| 2026-12-09 | `remote/uk.firstmention.api/automaton` | 2026-12-08T160013825363 -> 2026-12-09T021053376167 | 27 changed, 2 added, 5 removed | quiet |
| 2026-12-09 | `remote/io.github.whiteknightonhorse/apibase` | 2026-12-08T160015236920 -> 2026-12-09T021054670025 | 4 added | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso.5` | 2026-12-08T160014715778 -> 2026-12-09T021053777029 | 4 changed | quiet |
| 2026-12-09 | `remote/io.github.hermoso-ai/hermoso.15` | 2026-12-08T023845864147 -> 2026-12-09T021053488770 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113100 substantive, 53498 that changed only numbers (a catalogue counter ticking, a date), 1334 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 405 | 343 | 62 | 0 |
| `hermoso.ai` | 369 | 368 | 1 | 0 |
| `socialloop.ai` | 310 | 310 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65333 | 60806 | 4094 | 433 |
