# MCP server tool changes

Last change observed 2026-12-04T23:39:11+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

166200 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 159863 readings of hosted servers that found their tools changed; 5878 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-04 | `remote/com.synthexforge.x402/paid-agent-services` | 2026-12-04T114925538805 -> 2026-12-04T233913362068 | 3 changed | quiet |
| 2026-12-04 | `remote/org.quadfile/quadfile` | 2026-12-02T032907891179 -> 2026-12-04T233906417122 | 1 changed | quiet |
| 2026-12-04 | `remote/xyz.octio/octio` | 2026-12-04T013539280676 -> 2026-12-04T233904552284 | 1 changed | quiet |
| 2026-12-04 | `remote/ai.modulos/demo-booking` | 2026-12-04T114845297082 -> 2026-12-04T233903473614 | 3 changed | quiet |
| 2026-12-04 | `remote/tech.hskl/agent-life` | 2026-12-02T032844919238 -> 2026-12-04T233902988169 | 8 changed, 3 added | quiet |
| 2026-12-04 | `remote/studio.gradients/mcp` | 2026-12-04T153018810666 -> 2026-12-04T233902081610 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.EasyGerber/easygerber` | 2026-12-04T114821637757 -> 2026-12-04T233859819563 | 3 changed | quiet |
| 2026-12-04 | `remote/com.spawndra/genesis-tools` | 2026-12-02T221445625626 -> 2026-12-04T233848484944 | 4 added, 2 removed | review |
| 2026-12-04 | `remote/tech.upto/up-to-tech` | 2026-12-02T032704871590 -> 2026-12-04T233845886374 | 6 added | quiet |
| 2026-12-04 | `remote/com.ticketfairy/ticket-fairy-public-events` | 2026-12-03T081429945743 -> 2026-12-04T233846132362 | 11 changed | quiet |
| 2026-12-04 | `remote/dev.workers.8bitbudgets.uk-drops-feed/uk-drops-feed` | 2026-12-03T081122646749 -> 2026-12-04T233845398130 | 3 changed | review |
| 2026-12-04 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-04T013743857161 -> 2026-12-04T233845788834 | 6 changed (every tool) | quiet |
| 2026-12-04 | `remote/xyz.tereno/tereno` | 2026-12-02T032840501071 -> 2026-12-04T233843199994 | 4 changed | quiet |
| 2026-12-04 | `remote/io.github.TGS-checker/tracecheck` | 2026-12-02T032639200486 -> 2026-12-04T233843385490 | 3 changed | quiet |
| 2026-12-04 | `remote/com.sourcefoshan/furniture-tools` | 2026-12-04T114632517822 -> 2026-12-04T233843189531 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.Mapsdata-io/mapsdata` | 2026-12-04T140321109743 -> 2026-12-04T233840683953 | 3 changed | quiet |
| 2026-12-04 | `remote/com.entangleeq/pay-transparency` | 2026-12-03T081531907630 -> 2026-12-04T233841294493 | 1 changed | quiet |
| 2026-12-04 | `remote/com.avectic/pa-logiq` | 2026-12-03T081530643619 -> 2026-12-04T233839730294 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-04T013518245990 -> 2026-12-04T233839480123 | 1 changed | quiet |
| 2026-12-04 | `remote/com.thecharterdesk/yacht-charter` | 2026-12-03T081039701868 -> 2026-12-04T233840829936 | 2 changed | quiet |
| 2026-12-04 | `remote/com.onecoworking.www/mcp` | 2026-12-04T153131324089 -> 2026-12-04T233839902198 | 1 changed | quiet |
| 2026-12-04 | `remote/io.giftgenius/gift-genius` | 2026-12-04T114240041325 -> 2026-12-04T233838341530 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/x402-check` | 2026-12-03T081018804056 -> 2026-12-04T233837837723 | 2 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/web` | 2026-12-04T114548778834 -> 2026-12-04T233837821126 | 6 changed | quiet |
| 2026-12-04 | `remote/io.github.LouisLin0723/fatestar-ziwei` | 2026-12-04T013544453471 -> 2026-12-04T233838282039 | 2 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/text` | 2026-12-04T140300939357 -> 2026-12-04T233838054143 | 6 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/security` | 2026-12-03T081018831170 -> 2026-12-04T233837804246 | 3 changed | quiet |
| 2026-12-04 | `remote/gs.sundo/sundogs` | 2026-12-02T032548371778 -> 2026-12-04T233836106018 | 1 changed | quiet |
| 2026-12-04 | `remote/com.vectorstreamsystems/mbestudio` | 2026-12-03T081006234324 -> 2026-12-04T233835207158 | 7 added | quiet |
| 2026-12-04 | `remote/app.designmdpro/designmdpro` | 2026-12-04T153052458620 -> 2026-12-04T233832878359 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.Al0010/blitzscout` | 2026-12-02T032725355451 -> 2026-12-04T233830773235 | 1 changed | quiet |
| 2026-12-04 | `remote/no.apier/mcp` | 2026-12-04T013730473892 -> 2026-12-04T233829837896 | 11 changed | quiet |
| 2026-12-04 | `remote/com.soundprove/voice-bank` | 2026-12-04T013510371150 -> 2026-12-04T233835514671 | 1 changed, 1 added | quiet |
| 2026-12-04 | `remote/com.softwiro/templates` | 2026-12-04T013508315830 -> 2026-12-04T233829634283 | 1 changed | quiet |
| 2026-12-04 | `remote/app.floot.via-router/via-gateway` | 2026-12-04T013536071949 -> 2026-12-04T233830429040 | 2 changed | quiet |
| 2026-12-04 | `remote/ai.vizoo/vizooai` | 2026-12-04T114146703869 -> 2026-12-04T233829911630 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-04T152711992255 -> 2026-12-04T233828714539 | 1 changed | quiet |
| 2026-12-04 | `remote/com.worldofcine/movie-discovery` | 2026-12-04T013728346355 -> 2026-12-04T233828046918 | 6 changed | quiet |
| 2026-12-04 | `remote/com.wintraits/wintraits` | 2026-12-04T013727806133 -> 2026-12-04T233827224265 | 2 changed | quiet |
| 2026-12-04 | `remote/io.github.integrarobot/whyhumanoid` | 2026-12-04T013727633085 -> 2026-12-04T233826798391 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.dimabalony/whentofly` | 2026-12-04T013728261053 -> 2026-12-04T233826743940 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.Trav-Flo/traverse-marktdaten` | 2026-12-04T114114914423 -> 2026-12-04T233825724734 | 6 changed | quiet |
| 2026-12-04 | `remote/io.sibidz/sibidz` | 2026-12-04T013503082884 -> 2026-12-04T233826259788 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.LucaRSdeCo/sharecut-mcp` | 2026-12-02T032437779857 -> 2026-12-04T233822835916 | 1 added | quiet |
| 2026-12-04 | `remote/ai.shorti/shorti` | 2026-12-04T013500833184 -> 2026-12-04T233824760799 | 2 changed | quiet |
| 2026-12-04 | `remote/com.serviche/sergio` | 2026-12-04T013506447751 -> 2026-12-04T233826973609 | 2 changed | quiet |
| 2026-12-04 | `remote/org.townindex/directory` | 2026-12-02T032751549013 -> 2026-12-04T233824540961 | 2 changed | quiet |
| 2026-12-04 | `remote/org.veralabs/coach` | 2026-12-04T013722299978 -> 2026-12-04T233819730754 | 1 changed | quiet |
| 2026-12-04 | `remote/no.verako/verako` | 2026-12-04T013722933590 -> 2026-12-04T233820334161 | 1 added | quiet |
| 2026-12-04 | `remote/run.ultrapedia/ultrapedia` | 2026-12-04T114237120944 -> 2026-12-04T233817390197 | 1 changed | quiet |
| 2026-12-04 | `remote/cc.thecolony/mcp-server` | 2026-12-04T140258876688 -> 2026-12-04T233818632990 | 1 changed, 8 added | quiet |
| 2026-12-04 | `remote/com.roadcutco/roadcut` | 2026-12-04T152554516841 -> 2026-12-04T233816498901 | 1 changed | quiet |
| 2026-12-04 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-04T140235479022 -> 2026-12-04T233815652338 | 3 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/util` | 2026-12-04T114035876354 -> 2026-12-04T233814979034 | 14 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/images` | 2026-12-04T114035684745 -> 2026-12-04T233814835512 | 7 changed | quiet |
| 2026-12-04 | `remote/com.tcoaudit/tcoaudit-mcp` | 2026-12-02T032709218279 -> 2026-12-04T233813839634 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.fly.switch402/switch402` | 2026-12-04T013524111033 -> 2026-12-04T233813044275 | 2 added, 1 removed | review |
| 2026-12-04 | `remote/com.tjaz/quiz` | 2026-12-04T114205510507 -> 2026-12-04T233812700292 | 2 changed | quiet |
| 2026-12-04 | `remote/com.sulihuli/catalog` | 2026-12-03T081057717358 -> 2026-12-04T233812406495 | 2 changed | quiet |
| 2026-12-04 | `remote/no.pristavla/pristavla` | 2026-12-04T013448536822 -> 2026-12-04T233811810216 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 111605 substantive, 53264 that changed only numbers (a catalogue counter ticking, a date), 1331 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4977 | 4977 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 605 | 605 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 395 | 335 | 60 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| `socialloop.ai` | 301 | 301 | 0 | 0 |
| 13087 other operators | 63685 | 59692 | 3863 | 130 |
