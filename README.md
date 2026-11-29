# MCP server tool changes

Last change observed 2026-11-29T01:43:43+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

148959 changes to a tool definition: 5722 npm releases (5476 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 143237 readings of hosted servers that found their tools changed; 5320 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-29 | `remote/se.sistaminuten/travel-search` | 2026-11-28T171528059430 -> 2026-11-29T014344722588 | 1 changed | quiet |
| 2026-11-29 | `remote/io.taifoon/coordination-layer.1` | 2026-11-28T150033237539 -> 2026-11-29T014345376302 | 1 changed | review |
| 2026-11-29 | `remote/com.klarefi/mcp` | 2026-11-27T214248516910 -> 2026-11-29T014343207009 | 2 changed | quiet |
| 2026-11-29 | `remote/com.xaminat/xaminat` | 2026-11-27T145631270907 -> 2026-11-29T014341793602 | 5 changed, 2 added (every tool) | quiet |
| 2026-11-29 | `remote/studio.gradients/mcp` | 2026-11-28T171534925619 -> 2026-11-29T014340730798 | 1 changed | quiet |
| 2026-11-29 | `remote/no.verako/verako` | 2026-11-28T171521625160 -> 2026-11-29T014340859320 | 2 changed, 2 added | quiet |
| 2026-11-29 | `remote/app.usesnippet/snippet` | 2026-11-27T091108419395 -> 2026-11-29T014339609619 | 1 changed, 1 added | quiet |
| 2026-11-29 | `remote/xyz.urbangametheory/urban-game-theory` | 2026-11-28T083239055916 -> 2026-11-29T014340772098 | 2 changed | quiet |
| 2026-11-29 | `remote/fi.akkilahdot/travel-search` | 2026-11-28T171532760173 -> 2026-11-29T014338848203 | 1 changed | quiet |
| 2026-11-29 | `remote/com.torqueindex/truck-reference` | 2026-11-28T145758764775 -> 2026-11-29T014339267444 | 2 added | quiet |
| 2026-11-29 | `remote/io.github.liad142/yedapo` | 2026-11-28T083144116652 -> 2026-11-29T014339418098 | 2 changed (every tool) | quiet |
| 2026-11-29 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-11-28T083203359532 -> 2026-11-29T014338454584 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.MsingathiM/swapeazi` | 2026-11-27T144840502191 -> 2026-11-29T014338539625 | 2 changed | quiet |
| 2026-11-29 | `remote/com.thefomite/fomite` | 2026-11-28T083236541957 -> 2026-11-29T014339056026 | 1 changed | quiet |
| 2026-11-29 | `remote/com.weverlabs/agentic-rails` | 2026-11-28T083212871608 -> 2026-11-29T014347735450 | 8 added | quiet |
| 2026-11-29 | `remote/no.restplass/travel-search` | 2026-11-28T171527305951 -> 2026-11-29T014336605682 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.ceedot-rock/slid-phi-labs` | 2026-11-27T145227232713 -> 2026-11-29T014336526872 | 2 changed | quiet |
| 2026-11-29 | `remote/com.idosgames/platform` | 2026-11-28T145642024406 -> 2026-11-29T014336927756 | 1 changed | quiet |
| 2026-11-29 | `remote/io.deeplead/deeplead` | 2026-11-28T150128149590 -> 2026-11-29T014334879005 | 2 changed | quiet |
| 2026-11-29 | `remote/com.caelaralabs/seo` | 2026-11-27T091101784060 -> 2026-11-29T014335202375 | 1 changed | quiet |
| 2026-11-29 | `remote/io.rivenai/riven` | 2026-11-27T144719298209 -> 2026-11-29T014333904011 | 2 added | quiet |
| 2026-11-29 | `remote/io.github.TGS-checker/tracecheck` | 2026-11-28T150010778255 -> 2026-11-29T014334326059 | 1 changed | quiet |
| 2026-11-29 | `remote/dk.afbudsrejser/travel-search` | 2026-11-28T171523561530 -> 2026-11-29T014334531729 | 1 changed | quiet |
| 2026-11-29 | `remote/com.breadboardhub/circuits` | 2026-11-28T150120562972 -> 2026-11-29T014334724465 | 2 added | quiet |
| 2026-11-29 | `remote/jp.wariwari/wariwari` | 2026-11-28T150050824430 -> 2026-11-29T014333414320 | 5 removed | quiet |
| 2026-11-29 | `remote/io.theagentindex/agent-index` | 2026-11-28T145945277409 -> 2026-11-29T014333486607 | 2 added | quiet |
| 2026-11-29 | `remote/io.github.ohad6k/viberaven-guides` | 2026-11-27T171401086428 -> 2026-11-29T014332916678 | 3 changed | quiet |
| 2026-11-29 | `remote/com.andque/agent-data` | 2026-11-28T171525175409 -> 2026-11-29T014333797728 | 2 changed | quiet |
| 2026-11-29 | `remote/pro.aethel/company-interviews` | 2026-11-28T083137983174 -> 2026-11-29T014332510297 | 1 changed | quiet |
| 2026-11-29 | `remote/pl.finwire/data` | 2026-11-28T155842359802 -> 2026-11-29T014333826069 | 3 changed, 3 added | quiet |
| 2026-11-29 | `remote/io.trylode/lode` | 2026-11-27T091005649947 -> 2026-11-29T014332445193 | 7 changed | quiet |
| 2026-11-29 | `remote/com.professorotter/activities` | 2026-11-28T171508558241 -> 2026-11-29T014332436585 | 2 changed, 2 added | quiet |
| 2026-11-29 | `remote/com.prizepicksapi/server` | 2026-11-27T144642900105 -> 2026-11-29T014332311167 | 2 changed | review |
| 2026-11-29 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-11-28T171521791283 -> 2026-11-29T014330742525 | 1 changed | quiet |
| 2026-11-29 | `remote/ai.shorti/shorti` | 2026-11-28T145829386285 -> 2026-11-29T014330212522 | 2 changed | quiet |
| 2026-11-29 | `remote/io.motomarks/mcp` | 2026-11-27T091054402584 -> 2026-11-29T014329083362 | 8 changed (every tool) | quiet |
| 2026-11-29 | `remote/com.xipfax/fax` | 2026-11-28T083224396427 -> 2026-11-29T014327146264 | 2 changed | quiet |
| 2026-11-29 | `remote/net.repleader/mcp` | 2026-11-27T214226773085 -> 2026-11-29T014326601950 | 1 changed | quiet |
| 2026-11-29 | `remote/com.risetive/mcp` | 2026-11-27T145023268895 -> 2026-11-29T014326760637 | 2 changed | quiet |
| 2026-11-29 | `remote/app.rarylib/rarylib` | 2026-11-28T145715223286 -> 2026-11-29T014326365418 | 1 added | quiet |
| 2026-11-29 | `remote/re.rundata/temps-reel` | 2026-11-27T091000279826 -> 2026-11-29T014326977341 | 1 changed | quiet |
| 2026-11-29 | `remote/com.rivalsweeper/signals` | 2026-11-28T083218522821 -> 2026-11-29T014325793652 | 17 changed | quiet |
| 2026-11-29 | `remote/ai.rokha/rokha` | 2026-11-28T083133442551 -> 2026-11-29T014325521151 | 2 changed | quiet |
| 2026-11-29 | `remote/com.radarbg/radar-tools` | 2026-11-28T171511880081 -> 2026-11-29T014325802405 | 2 changed | quiet |
| 2026-11-29 | `remote/com.productclank/productclank` | 2026-11-28T145215496881 -> 2026-11-29T014324805230 | 6 changed, 6 added | review |
| 2026-11-29 | `remote/com.nomidmdm/nomid-mdm` | 2026-11-27T144317059904 -> 2026-11-29T014323681775 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.nanoodlecom/nanoodle-mcp` | 2026-11-28T083212981834 -> 2026-11-29T014323004719 | 1 changed | review |
| 2026-11-29 | `remote/gg.pixly/mcp` | 2026-11-28T171517157915 -> 2026-11-29T014324161612 | 1 changed | quiet |
| 2026-11-29 | `remote/io.github.Playpowerpolitics/powerplayers` | 2026-11-28T083130230853 -> 2026-11-29T014322299737 | 3 changed | quiet |
| 2026-11-29 | `remote/family.polypad/polypad` | 2026-11-28T160035675340 -> 2026-11-29T014322538132 | 2 added | review |
| 2026-11-29 | `remote/network.moonbeam.next/paid-calls` | 2026-11-28T145542024201 -> 2026-11-29T014321230167 | 1 changed | review |
| 2026-11-29 | `remote/com.multicinesortega/cartelera` | 2026-11-28T083146106186 -> 2026-11-29T014320733926 | 1 changed | quiet |
| 2026-11-29 | `remote/com.convertlyft/convertlyft` | 2026-11-28T083156411388 -> 2026-11-29T014320205208 | 1 changed | quiet |
| 2026-11-29 | `remote/co.neverapply/neverapply` | 2026-11-28T155915070208 -> 2026-11-29T014319996151 | 2 added | quiet |
| 2026-11-29 | `remote/ai.codegene/codegene` | 2026-11-28T083155630000 -> 2026-11-29T014319084008 | 1 changed | quiet |
| 2026-11-29 | `remote/com.caelaralabs/media` | 2026-11-27T090948693593 -> 2026-11-29T014318182006 | 1 changed | quiet |
| 2026-11-29 | `remote/cn.aigoes/software-toolbox` | 2026-11-27T144051548020 -> 2026-11-29T014320939592 | 3 changed | quiet |
| 2026-11-29 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-11-28T083159364899 -> 2026-11-29T014318607770 | 2 changed | quiet |
| 2026-11-29 | `remote/io.giftgenius/gift-genius` | 2026-11-27T171506708226 -> 2026-11-29T014317393343 | 3 changed | quiet |
| 2026-11-29 | `remote/com.whywontai/ai-visibility` | 2026-11-28T083122574113 -> 2026-11-29T014317385560 | 2 changed, 7 added | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 100406 substantive, 47274 that changed only numbers (a catalogue counter ticking, a date), 1279 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 82353 | 38412 | 43941 | 0 |
| `a2awire.com` | 4371 | 4371 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 571 | 571 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 403 | 403 | 0 | 0 |
| `revmesh2074.workers.dev` | 384 | 324 | 60 | 0 |
| `sistaminuten.se` | 297 | 7 | 0 | 290 |
| `afbudsrejser.dk` | 296 | 7 | 0 | 289 |
| `akkilahdot.fi` | 296 | 7 | 0 | 289 |
| `restplass.no` | 296 | 7 | 0 | 289 |
| `socialloop.ai` | 286 | 286 | 0 | 0 |
| 11974 other operators | 56497 | 53102 | 3273 | 122 |
