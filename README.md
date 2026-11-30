# MCP server tool changes

Last change observed 2026-11-30T09:07:46+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

152181 changes to a tool definition: 5853 npm releases (5607 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 146328 readings of hosted servers that found their tools changed; 5409 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-30 | `remote/se.sistaminuten/travel-search` | 2026-11-29T225815244070 -> 2026-11-30T090747152908 | 1 changed | quiet |
| 2026-11-30 | `remote/io.taifoon/coordination-layer.1` | 2026-11-29T225816160992 -> 2026-11-30T090748291929 | 1 changed | review |
| 2026-11-30 | `remote/com.klarefi/mcp` | 2026-11-29T014343207009 -> 2026-11-30T090745800063 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.TMcodingarc/bull-otc` | 2026-11-29T130452758732 -> 2026-11-30T090742328767 | 1 changed | quiet |
| 2026-11-30 | `remote/com.wherbi/shopping` | 2026-11-29T160518600253 -> 2026-11-30T090738527350 | 8 changed (every tool) | quiet |
| 2026-11-30 | `remote/ai.whatsupin/events` | 2026-11-28T083239037949 -> 2026-11-30T090736023910 | 5 changed | quiet |
| 2026-11-30 | `remote/com.vynqlo/vynqlo-mcp` | 2026-11-28T171522992094 -> 2026-11-30T090732044664 | 1 changed | quiet |
| 2026-11-30 | `remote/com.vet402/vet402` | 2026-11-29T130358216934 -> 2026-11-30T090730683533 | 1 added | quiet |
| 2026-11-30 | `remote/app.usesnippet/snippet` | 2026-11-29T014339609619 -> 2026-11-30T090726775732 | 13 changed | quiet |
| 2026-11-30 | `remote/dev.tradestats/tradestats` | 2026-11-28T160108063385 -> 2026-11-30T090727134578 | 1 added | quiet |
| 2026-11-30 | `remote/com.tradermarketcap/prices` | 2026-11-29T130323578310 -> 2026-11-30T090721797259 | 1 added | quiet |
| 2026-11-30 | `remote/com.thefomite/fomite` | 2026-11-29T014339056026 -> 2026-11-30T090717573363 | 1 changed | quiet |
| 2026-11-30 | `remote/work.agentexchange/defi-vs-risk-free-spread` | 2026-11-28T145705847692 -> 2026-11-30T090708279933 | 1 changed | review |
| 2026-11-30 | `remote/io.rivenai/riven` | 2026-11-29T014333904011 -> 2026-11-30T090656091246 | 3 added | quiet |
| 2026-11-30 | `remote/io.github.joelp22-maker/referencesource` | 2026-11-28T145545170588 -> 2026-11-30T090652367530 | 1 changed | quiet |
| 2026-11-30 | `remote/ai.priorlight/priorlight` | 2026-11-29T225757789402 -> 2026-11-30T090645130397 | 1 changed | quiet |
| 2026-11-30 | `remote/com.prepportglobal/service-planner` | 2026-11-29T225757241246 -> 2026-11-30T090642802355 | 1 changed | quiet |
| 2026-11-30 | `remote/com.partstable/mcp` | 2026-11-29T130008541952 -> 2026-11-30T090634318765 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.moralito311-andr/andreax` | 2026-11-29T130003834991 -> 2026-11-30T090633095687 | 2 added | review |
| 2026-11-30 | `remote/io.outil/outil` | 2026-11-29T225756253344 -> 2026-11-30T090636265862 | 2 changed, 19 added | quiet |
| 2026-11-30 | `remote/io.github.donofdebt/ouncescout` | 2026-11-28T145438299357 -> 2026-11-30T090630294336 | 17 changed | quiet |
| 2026-11-30 | `remote/com.missyera/missyera` | 2026-11-28T145350462142 -> 2026-11-30T090609439212 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.nanoodlecom/nanoodle-mcp` | 2026-11-29T225742930455 -> 2026-11-30T090554722815 | 15 changed (every tool) | quiet |
| 2026-11-30 | `remote/dev.kitscout/kitscout` | 2026-11-29T125643242046 -> 2026-11-30T090550459693 | 1 changed | quiet |
| 2026-11-30 | `remote/com.jojapi/sms-verify` | 2026-11-29T125640542553 -> 2026-11-30T090551454677 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.grzesir/botspot-trading` | 2026-11-29T125526688037 -> 2026-11-30T090541001833 | 2 changed | review |
| 2026-11-30 | `remote/ai.codegene/codegene` | 2026-11-29T225737118952 -> 2026-11-30T090541022446 | 1 changed | quiet |
| 2026-11-30 | `remote/ai.meshtool/meshmarket` | 2026-11-29T225735998311 -> 2026-11-30T090534293195 | 6 removed | quiet |
| 2026-11-30 | `remote/pl.kiedysport/sport` | 2026-11-29T225735683734 -> 2026-11-30T090528358554 | 3 changed | quiet |
| 2026-11-30 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-11-29T130447124591 -> 2026-11-30T090528549938 | 2 changed | quiet |
| 2026-11-30 | `remote/com.whizbrew/whizbrew` | 2026-11-29T225726508166 -> 2026-11-30T090524729314 | 3 changed | quiet |
| 2026-11-30 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-11-29T125338952409 -> 2026-11-30T090524460711 | 2 changed | quiet |
| 2026-11-30 | `remote/io.github.TokyoFuturo/tokyo-futuro` | 2026-11-29T130255991596 -> 2026-11-30T090521813883 | 1 changed, 6 added | quiet |
| 2026-11-30 | `remote/cc.thecolony/mcp-server` | 2026-11-29T225721508627 -> 2026-11-30T090522473406 | 1 changed | quiet |
| 2026-11-30 | `remote/work.agentexchange/web-geo` | 2026-11-28T150021326380 -> 2026-11-30T090519849594 | 2 changed | review |
| 2026-11-30 | `remote/work.agentexchange/dex-token-data` | 2026-11-28T150021291366 -> 2026-11-30T090519724199 | 1 changed | review |
| 2026-11-30 | `remote/work.agentexchange/country-economic-indicators` | 2026-11-28T150020396839 -> 2026-11-30T090519717615 | 1 changed | review |
| 2026-11-30 | `remote/work.agentexchange/chain-reads` | 2026-11-28T150020416262 -> 2026-11-30T090519498046 | 5 changed | review |
| 2026-11-30 | `remote/io.github.ulasarslan6262-ui/speedbot` | 2026-11-29T130152154343 -> 2026-11-30T090520612743 | 22 changed | quiet |
| 2026-11-30 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-11-29T014308798345 -> 2026-11-30T090518242754 | 1 changed | quiet |
| 2026-11-30 | `remote/com.imagiolabs.www/imagio-relay` | 2026-11-29T160230453751 -> 2026-11-30T090516203925 | 146 changed (every tool) | review |
| 2026-11-30 | `remote/io.github.jweezy119/Pabandi` | 2026-11-29T225708562340 -> 2026-11-30T090513997758 | 1 added | quiet |
| 2026-11-30 | `remote/io.github.wellknownmcp/ia-asso` | 2026-11-29T225731999639 -> 2026-11-30T090516953686 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.ssitdeveloper/zorqelio` | 2026-11-28T150246393036 -> 2026-11-30T090510086788 | 12 changed | quiet |
| 2026-11-30 | `remote/io.github.liad142/yedapo` | 2026-11-29T130720781335 -> 2026-11-30T090509182198 | 2 changed (every tool) | quiet |
| 2026-11-30 | `remote/io.github.TillaCrypto/tilla-mcp` | 2026-11-29T125725567213 -> 2026-11-30T090509729907 | 2 changed, 6 added | quiet |
| 2026-11-30 | `remote/no.restplass/travel-search` | 2026-11-29T225659993063 -> 2026-11-30T090508637459 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.switchwize/switchwize-mcp` | 2026-11-29T130215962338 -> 2026-11-30T090508162625 | 2 changed | quiet |
| 2026-11-30 | `remote/io.github.horizon-pulse/horizon-pulse` | 2026-11-29T225730041293 -> 2026-11-30T090511091322 | 1 added | review |
| 2026-11-30 | `remote/dev.pages.hodoyoku/japan-data` | 2026-11-29T125303283960 -> 2026-11-30T090510688117 | 1 added | quiet |
| 2026-11-30 | `remote/io.github.racharmi/ohgiftplease` | 2026-11-29T130204220868 -> 2026-11-30T090507106910 | 2 changed | quiet |
| 2026-11-30 | `remote/com.findleademails/mcp` | 2026-11-28T150136656855 -> 2026-11-30T090507321821 | 6 changed (every tool) | quiet |
| 2026-11-30 | `remote/dk.afbudsrejser/travel-search` | 2026-11-29T225658179189 -> 2026-11-30T090506266017 | 1 changed | quiet |
| 2026-11-30 | `remote/com.86hc/hongkong-company` | 2026-11-29T130603146791 -> 2026-11-30T090507382506 | 3 changed | quiet |
| 2026-11-30 | `remote/studio.gradients/mcp` | 2026-11-29T225743372566 -> 2026-11-30T090505394271 | 1 changed | quiet |
| 2026-11-30 | `remote/net.jpbiz/japan-business-trip` | 2026-11-28T150228360003 -> 2026-11-30T090506782623 | 2 changed | quiet |
| 2026-11-30 | `remote/io.github.hey-research-lab/hey-research` | 2026-11-29T125300238256 -> 2026-11-30T090514206164 | 4 changed | quiet |
| 2026-11-30 | `remote/io.github.EasyGerber/easygerber` | 2026-11-29T130143261730 -> 2026-11-30T090504411672 | 16 changed (every tool) | quiet |
| 2026-11-30 | `remote/com.codestringers/mcp` | 2026-11-29T130139268489 -> 2026-11-30T090503954290 | 2 changed | quiet |
| 2026-11-30 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-11-29T014338454584 -> 2026-11-30T090503505175 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 101639 substantive, 49247 that changed only numbers (a catalogue counter ticking, a date), 1295 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 84220 | 38424 | 45796 | 0 |
| `a2awire.com` | 4509 | 4509 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 576 | 576 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 403 | 403 | 0 | 0 |
| `revmesh2074.workers.dev` | 384 | 324 | 60 | 0 |
| `sistaminuten.se` | 302 | 8 | 0 | 294 |
| `afbudsrejser.dk` | 301 | 8 | 0 | 293 |
| `akkilahdot.fi` | 301 | 8 | 0 | 293 |
| `restplass.no` | 301 | 8 | 0 | 293 |
| `socialloop.ai` | 291 | 291 | 0 | 0 |
| 12110 other operators | 57684 | 54171 | 3391 | 122 |
