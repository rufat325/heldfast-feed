# MCP server tool changes

Last change observed 2026-12-12T01:59:08+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168428 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162091 readings of hosted servers that found their tools changed; 6012 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-12 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-11T061405805550 -> 2026-12-12T015915644685 | 6 changed (every tool) | quiet |
| 2026-12-12 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-11T061401292766 -> 2026-12-12T015913402018 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.dimabalony/whentofly` | 2026-12-11T061358473541 -> 2026-12-12T015908357172 | 1 changed | quiet |
| 2026-12-12 | `remote/ai.whatsupin/events` | 2026-12-11T061353445030 -> 2026-12-12T015905939982 | 7 changed | quiet |
| 2026-12-12 | `remote/com.thefomite/fomite` | 2026-12-11T061353509160 -> 2026-12-12T015901466555 | 1 changed | quiet |
| 2026-12-12 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-11T061348183711 -> 2026-12-12T015857394498 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-11T061345280433 -> 2026-12-12T015848137433 | 1 changed, 1 added | quiet |
| 2026-12-12 | `remote/com.phantompipe/phantom-pipe` | 2026-12-11T061340217360 -> 2026-12-12T015836674545 | 1 changed, 2 added | quiet |
| 2026-12-12 | `remote/com.partstable/mcp` | 2026-12-11T061338870939 -> 2026-12-12T015836463904 | 1 changed | quiet |
| 2026-12-12 | `remote/io.outil/outil` | 2026-12-11T061343210872 -> 2026-12-12T015837655779 | 5 changed | quiet |
| 2026-12-12 | `remote/io.l3r/mcp` | 2026-12-11T061324473168 -> 2026-12-12T015823558456 | 2 changed | quiet |
| 2026-12-12 | `remote/io.kompare/search` | 2026-12-11T061326992176 -> 2026-12-12T015823382439 | 2 changed | quiet |
| 2026-12-12 | `remote/io.github.grzesir/botspot-trading` | 2026-12-11T061324237773 -> 2026-12-12T015810653164 | 2 changed | quiet |
| 2026-12-12 | `remote/pl.kiedysport/sport` | 2026-12-10T090458276057 -> 2026-12-12T015802079185 | 2 changed | quiet |
| 2026-12-12 | `remote/xyz.octio/octio` | 2026-12-11T061355520828 -> 2026-12-12T015754692202 | 1 changed | quiet |
| 2026-12-12 | `remote/com.patchmcp/patch` | 2026-12-11T061355763149 -> 2026-12-12T015755539553 | 1 changed | quiet |
| 2026-12-12 | `remote/studio.gradients/mcp` | 2026-12-11T061354859769 -> 2026-12-12T015754139282 | 1 changed | quiet |
| 2026-12-12 | `remote/com.croisa/mcp` | 2026-12-11T061350470386 -> 2026-12-12T015752627048 | 1 changed | quiet |
| 2026-12-12 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-11T061350101555 -> 2026-12-12T015752362929 | 2 changed | quiet |
| 2026-12-12 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-11T061344561149 -> 2026-12-12T015748432433 | 1 changed | quiet |
| 2026-12-12 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-11T061344286110 -> 2026-12-12T015746371685 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.solvettle/solvettle` | 2026-12-11T061347397802 -> 2026-12-12T015752629648 | 12 changed (every tool) | quiet |
| 2026-12-12 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-11T061344400194 -> 2026-12-12T015742903956 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.QDThead/signal-lab` | 2026-12-11T061342091081 -> 2026-12-12T015742399810 | 1 changed | quiet |
| 2026-12-12 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-10T090454254756 -> 2026-12-12T015742297867 | 6 changed | review |
| 2026-12-12 | `remote/com.enhancedint/es-luxury` | 2026-12-10T090436352487 -> 2026-12-12T015748061566 | 2 changed | quiet |
| 2026-12-12 | `remote/com.multicinesortega/cartelera` | 2026-12-11T061335034503 -> 2026-12-12T015741266224 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-11T061327498896 -> 2026-12-12T015742228518 | 4 changed | quiet |
| 2026-12-12 | `remote/com.toiseai/toise` | 2026-12-11T061328937159 -> 2026-12-12T015740305135 | 1 changed, 1 added | quiet |
| 2026-12-12 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-10T090429060064 -> 2026-12-12T015734014973 | 89 changed, 6 added | review |
| 2026-12-12 | `remote/io.github.magichourhq/magic-hour` | 2026-12-11T061312481888 -> 2026-12-12T015727386759 | 6 changed, 2 added | quiet |
| 2026-12-12 | `remote/com.ortexo/mcp` | 2026-12-11T061315842406 -> 2026-12-12T015730521794 | 3 changed | quiet |
| 2026-12-12 | `remote/fr.ip73/ip73` | 2026-12-11T061308256281 -> 2026-12-12T015726421964 | 2 changed | quiet |
| 2026-12-12 | `remote/com.exploreworldai.legal/novacopilot` | 2026-12-11T061309968146 -> 2026-12-12T015730382965 | 18 changed | quiet |
| 2026-12-12 | `remote/ru.arckep/mcp` | 2026-12-11T061312886173 -> 2026-12-12T015734979702 | 4 changed, 3 added | quiet |
| 2026-12-12 | `remote/net.hotelrefund/price-tracker` | 2026-12-11T061306909986 -> 2026-12-12T015725374449 | 1 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.7` | 2026-12-10T090418697303 -> 2026-12-12T015729983688 | 7 changed, 1 added | quiet |
| 2026-12-12 | `remote/com.solarimoney/solari` | 2026-12-10T090417243452 -> 2026-12-12T015728747759 | 2 changed, 4 added | quiet |
| 2026-12-12 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-11T061304398072 -> 2026-12-12T015730348500 | 1 changed | quiet |
| 2026-12-12 | `remote/org.polyform/polyform` | 2026-12-11T061305338325 -> 2026-12-12T015724654582 | 49 added | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-10T090416428980 -> 2026-12-12T015725144554 | 3 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.6` | 2026-12-10T090419104386 -> 2026-12-12T015725385594 | 45 changed, 2 added | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.1` | 2026-12-10T090423613419 -> 2026-12-12T015729685204 | 94 changed, 3 added | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-10T090417227510 -> 2026-12-12T015726609917 | 45 changed, 2 added | quiet |
| 2026-12-12 | `remote/com.x402toolshop/tools` | 2026-12-10T090413646331 -> 2026-12-12T015724087418 | 1 changed | quiet |
| 2026-12-12 | `remote/com.enhancedint/shesmydoglady` | 2026-12-10T090419113938 -> 2026-12-12T015725194289 | 2 changed | quiet |
| 2026-12-12 | `remote/com.doseedo/doseedo` | 2026-12-11T061302944386 -> 2026-12-12T015722741481 | 2 changed | quiet |
| 2026-12-12 | `remote/jp.cloneai.ai/agent-hub` | 2026-12-11T061305740046 -> 2026-12-12T015724861223 | 2 changed | quiet |
| 2026-12-12 | `remote/io.sslip.2-29-135-242/radar-agent-tools` | 2026-12-11T061305942826 -> 2026-12-12T015725735054 | 70 changed, 120 added | review |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.5` | 2026-12-10T090414906000 -> 2026-12-12T015723807042 | 48 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.15` | 2026-12-10T090414700211 -> 2026-12-12T015723022359 | 4 changed | quiet |
| 2026-12-12 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-10T090416007109 -> 2026-12-12T015723722122 | 14 changed | quiet |
| 2026-12-12 | `remote/com.padawanconsulting/agentstall` | 2026-12-10T090412485261 -> 2026-12-12T015723558710 | 1 added | quiet |
| 2026-12-12 | `remote/com.daedalmap/county-map` | 2026-12-11T061302932288 -> 2026-12-12T015721554356 | 5 changed | quiet |
| 2026-12-12 | `remote/com.cazimedia.agentnative/government-public-open-data-datasets-federal-state-city-statistics-census-records-police-education-schools` | 2026-12-10T090412441206 -> 2026-12-12T015723566251 | 6 changed | quiet |
| 2026-12-12 | `remote/uk.firstmention.api/automaton` | 2026-12-11T061303891669 -> 2026-12-12T015721652315 | 43 changed, 11 added, 7 removed | quiet |
| 2026-12-12 | `remote/io.github.whiteknightonhorse/apibase` | 2026-12-11T061303524653 -> 2026-12-12T015724764735 | 3 added | quiet |
| 2026-12-12 | `remote/io.github.Nutshell2000/agent-data-tools-web` | 2026-12-11T061302231820 -> 2026-12-12T015724172451 | 1 changed | quiet |
| 2026-12-12 | `remote/com.doseedo/film-score` | 2026-12-11T061300931481 -> 2026-12-12T015720810064 | 2 changed | quiet |
| 2026-12-12 | `remote/com.cazimedia.agentnative/official-provenance-aggregations-insights-free-samples-open-data` | 2026-12-10T090412756608 -> 2026-12-12T015722543088 | 6 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113501 substantive, 53592 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `revmesh2074.workers.dev` | 412 | 350 | 62 | 0 |
| `hermoso.ai` | 409 | 408 | 1 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 314 | 314 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 65778 | 61156 | 4188 | 434 |
