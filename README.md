# MCP server tool changes

Last change observed 2026-11-29T22:58:16+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

151975 changes to a tool definition: 5853 npm releases (5607 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 146122 readings of hosted servers that found their tools changed; 5374 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-29 | `remote/com.yangopen/mcp` | 2026-11-29T130609419409 -> 2026-11-29T225816758954 | 1 changed | quiet |
| 2026-11-29 | `remote/se.sistaminuten/travel-search` | 2026-11-29T160638591299 -> 2026-11-29T225815244070 | 1 changed | quiet |
| 2026-11-29 | `remote/io.taifoon/coordination-layer.1` | 2026-11-29T130548766109 -> 2026-11-29T225816160992 | 1 changed | review |
| 2026-11-29 | `remote/io.github.girapphe/memostem` | 2026-11-29T135135392255 -> 2026-11-29T225815841428 | 2 changed, 2 added | quiet |
| 2026-11-29 | `remote/coach.marian/mentoring-inquiry-builder` | 2026-11-28T150004707468 -> 2026-11-29T225814434439 | 1 changed | quiet |
| 2026-11-29 | `remote/com.idosgames/platform` | 2026-11-29T014336927756 -> 2026-11-29T225803542202 | 19 changed | quiet |
| 2026-11-29 | `remote/pl.finwire/data` | 2026-11-29T130048334701 -> 2026-11-29T225759769387 | 2 changed | quiet |
| 2026-11-29 | `remote/com.professorotter/activities` | 2026-11-29T014332436585 -> 2026-11-29T225757858978 | 3 changed | quiet |
| 2026-11-29 | `remote/ai.priorlight/priorlight` | 2026-11-29T130041608156 -> 2026-11-29T225757789402 | 2 added, 13 removed | quiet |
| 2026-11-29 | `remote/com.prepportglobal/service-planner` | 2026-11-29T130037073645 -> 2026-11-29T225757241246 | 3 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.postalref/postalref` | 2026-11-28T145517030687 -> 2026-11-29T225758697364 | 2 changed | quiet |
| 2026-11-29 | `remote/dev.pcbbrew/pcbbrew` | 2026-11-27T144610600003 -> 2026-11-29T225755672272 | 2 changed, 3 added, 21 removed | quiet |
| 2026-11-29 | `remote/com.paidhandshake/exchange` | 2026-11-28T083227663799 -> 2026-11-29T225754839804 | 1 added | quiet |
| 2026-11-29 | `remote/io.outil/outil` | 2026-11-28T155756940437 -> 2026-11-29T225756253344 | 15 changed | quiet |
| 2026-11-29 | `remote/com.owlchart/owlchart` | 2026-11-29T160034742279 -> 2026-11-29T225755412018 | 4 changed, 1 added | quiet |
| 2026-11-29 | `remote/com.xipfax/fax` | 2026-11-29T125837962781 -> 2026-11-29T225750196499 | 1 changed | quiet |
| 2026-11-29 | `remote/tech.tresbien/drupal-code-query` | 2026-11-29T155844401391 -> 2026-11-29T225748329474 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.corsur/swarm-tips` | 2026-11-27T144408614612 -> 2026-11-29T225746677147 | 1 changed, 7 added | quiet |
| 2026-11-29 | `remote/io.github.zodiacs-org/zodiacs` | 2026-11-29T130235611867 -> 2026-11-29T225745303711 | 8 changed, 5 added | quiet |
| 2026-11-29 | `remote/com.productclank/productclank` | 2026-11-29T014324805230 -> 2026-11-29T225745154106 | 1 changed | quiet |
| 2026-11-29 | `remote/studio.gradients/mcp` | 2026-11-29T160735450762 -> 2026-11-29T225743372566 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.nanoodlecom/nanoodle-mcp` | 2026-11-29T014323004719 -> 2026-11-29T225742930455 | 1 changed | review |
| 2026-11-29 | `remote/fi.akkilahdot/travel-search` | 2026-11-29T160707105946 -> 2026-11-29T225741448409 | 1 changed | quiet |
| 2026-11-29 | `remote/com.weverlabs/agentic-rails` | 2026-11-29T014347735450 -> 2026-11-29T225750787434 | 8 added | quiet |
| 2026-11-29 | `remote/dev.vetagent/vetagent` | 2026-11-29T130101359247 -> 2026-11-29T225739319666 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.ronrey/comos-federation` | 2026-11-28T145013915598 -> 2026-11-29T225737903163 | 4 changed, 1 added | review |
| 2026-11-29 | `remote/ai.codegene/codegene` | 2026-11-29T125536222911 -> 2026-11-29T225737118952 | 4 changed | quiet |
| 2026-11-29 | `remote/com.aura-historia/mcp` | 2026-11-29T125518815605 -> 2026-11-29T225737415517 | 6 changed | quiet |
| 2026-11-29 | `remote/io.github.qxxx5vyd77-byte/directors-lookbook` | 2026-11-29T155417455937 -> 2026-11-29T225734749650 | 1 changed | quiet |
| 2026-11-29 | `remote/com.andque/agent-data` | 2026-11-29T014333797728 -> 2026-11-29T225735862863 | 18 changed (every tool) | quiet |
| 2026-11-29 | `remote/ai.meshtool/meshmarket` | 2026-11-29T125428933566 -> 2026-11-29T225735998311 | 1 removed | quiet |
| 2026-11-29 | `remote/works.jobsweep/jobsweep` | 2026-11-27T143934893985 -> 2026-11-29T225734487045 | 1 changed | quiet |
| 2026-11-29 | `remote/pl.kiedysport/sport` | 2026-11-29T125350610875 -> 2026-11-29T225735683734 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.EzeAlfaro/legible-check` | 2026-11-29T125404446438 -> 2026-11-29T225734238515 | 2 added | review |
| 2026-11-29 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-11-29T160425071215 -> 2026-11-29T225733035868 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.benzatkulak-collab/socialperks` | 2026-11-27T145135673291 -> 2026-11-29T225732515351 | 2 changed | quiet |
| 2026-11-29 | `remote/eu.surfbooking/surfbooking` | 2026-11-27T214256168880 -> 2026-11-29T225732542954 | 3 changed | quiet |
| 2026-11-29 | `remote/ai.instabids/instabids` | 2026-11-29T135102450081 -> 2026-11-29T225732651737 | 4 changed | quiet |
| 2026-11-29 | `remote/io.github.wellknownmcp/ia-asso` | 2026-11-29T125314393105 -> 2026-11-29T225731999639 | 1 changed | quiet |
| 2026-11-29 | `remote/com.simowl/esim` | 2026-11-27T145122661986 -> 2026-11-29T225732190840 | 1 added | quiet |
| 2026-11-29 | `remote/io.github.horizon-pulse/horizon-pulse` | 2026-11-29T155302329307 -> 2026-11-29T225730041293 | 7 changed | quiet |
| 2026-11-29 | `remote/net.repleader/mcp` | 2026-11-29T125806174146 -> 2026-11-29T225728746122 | 1 added | quiet |
| 2026-11-29 | `remote/io.giftgenius/gift-genius` | 2026-11-29T014317393343 -> 2026-11-29T225728100932 | 1 added | quiet |
| 2026-11-29 | `remote/app.rarylib/rarylib` | 2026-11-29T135205095142 -> 2026-11-29T225729089127 | 22 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.rabbitimport/rabbit` | 2026-11-29T135144967715 -> 2026-11-29T225728053843 | 2 changed | quiet |
| 2026-11-29 | `remote/com.calmido/phone-number-lookup` | 2026-11-28T150307177749 -> 2026-11-29T225728471660 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.financeratecalc/frc-mcp` | 2026-11-29T155140691594 -> 2026-11-29T225725963748 | 2 changed | quiet |
| 2026-11-29 | `remote/com.whizbrew/whizbrew` | 2026-11-29T014316505345 -> 2026-11-29T225726508166 | 3 changed | quiet |
| 2026-11-29 | `remote/io.github.brawlaphant/vealth` | 2026-11-28T083156157381 -> 2026-11-29T225724931762 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.PhoenixClaw01/phoenix-collective` | 2026-11-28T145632099983 -> 2026-11-29T225725503409 | 7 changed | quiet |
| 2026-11-29 | `remote/network.moonbeam.next/paid-calls` | 2026-11-29T125632959055 -> 2026-11-29T225721722062 | 1 changed | review |
| 2026-11-29 | `remote/il.co.taseli/taseli.1` | 2026-11-29T014313141154 -> 2026-11-29T225721117798 | 1 changed | quiet |
| 2026-11-29 | `remote/com.multicinesortega/cartelera` | 2026-11-29T125622000981 -> 2026-11-29T225721179898 | 1 changed | quiet |
| 2026-11-29 | `remote/cc.thecolony/mcp-server` | 2026-11-29T160447540474 -> 2026-11-29T225721508627 | 2 added | quiet |
| 2026-11-29 | `remote/io.github.diy-accounting-uk/diya-submit` | 2026-11-28T150028786674 -> 2026-11-29T225721048047 | 12 added, 3 removed | quiet |
| 2026-11-29 | `remote/com.sonarconnections/sonar-connections` | 2026-11-27T214209962782 -> 2026-11-29T225717770939 | 2 changed | quiet |
| 2026-11-29 | `remote/com.turbonotify/turbo-notify` | 2026-11-28T145442425621 -> 2026-11-29T225716764492 | 1 changed | quiet |
| 2026-11-29 | `remote/il.co.taseli/taseli` | 2026-11-29T014316145843 -> 2026-11-29T225715078067 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.corsur/shillbot` | 2026-11-27T144615788292 -> 2026-11-29T225713215873 | 1 changed, 5 added | quiet |
| 2026-11-29 | `remote/dev.qrdx/qrdx` | 2026-11-29T125501242522 -> 2026-11-29T225712371429 | 4 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 101480 substantive, 49204 that changed only numbers (a catalogue counter ticking, a date), 1291 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 84220 | 38424 | 45796 | 0 |
| `a2awire.com` | 4509 | 4509 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 575 | 575 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 403 | 403 | 0 | 0 |
| `revmesh2074.workers.dev` | 384 | 324 | 60 | 0 |
| `sistaminuten.se` | 301 | 8 | 0 | 293 |
| `afbudsrejser.dk` | 300 | 8 | 0 | 292 |
| `akkilahdot.fi` | 300 | 8 | 0 | 292 |
| `restplass.no` | 300 | 8 | 0 | 292 |
| `socialloop.ai` | 290 | 290 | 0 | 0 |
| 12110 other operators | 57484 | 54014 | 3348 | 122 |
