# MCP server tool changes

Last change observed 2026-12-04T11:49:45+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

165574 changes to a tool definition: 6330 npm releases (6084 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 159244 readings of hosted servers that found their tools changed; 5853 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-04 | `remote/com.zayley/guide` | 2026-12-04T013611784782 -> 2026-12-04T114946661692 | 8 changed | quiet |
| 2026-12-04 | `remote/ru.zakazat-zvezdu/stars` | 2026-11-05T115759241000 -> 2026-12-04T114948031380 | 1 changed, 1 added | quiet |
| 2026-12-04 | `remote/io.github.000takahashi/yunyu-rieki` | 2026-12-02T033237110286 -> 2026-12-04T114944990689 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.cyanheads/zenodo-mcp-server` | 2026-11-22T104419438201 -> 2026-12-04T114938769396 | 6 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.wyroapi/wyro.1` | 2026-12-01T031619219776 -> 2026-12-04T114935697743 | 1 added | quiet |
| 2026-12-04 | `remote/me.wehome/stays` | 2026-12-03T081420915462 -> 2026-12-04T114934374021 | 1 changed, 1 added | quiet |
| 2026-12-04 | `remote/com.uicapsule/components` | 2026-12-03T081413323171 -> 2026-12-04T114928579828 | 3 changed | quiet |
| 2026-12-04 | `remote/uk.co.trailersite/trailersite` | 2026-11-30T150326647477 -> 2026-12-04T114927330821 | 1 changed | quiet |
| 2026-12-04 | `remote/com.synthexforge.x402/paid-agent-services` | 2026-11-21T151220951825 -> 2026-12-04T114925538805 | 5 changed | quiet |
| 2026-12-04 | `remote/com.stayportland/mcp` | 2026-10-25T102558480284 -> 2026-12-04T114920390199 | 2 changed | quiet |
| 2026-12-04 | `remote/io.github.jenny-ouyang/vibe-coding-builders` | 2026-11-23T185603376105 -> 2026-12-04T114917029684 | 1 changed | quiet |
| 2026-12-04 | `remote/no.restplass/travel-search` | 2026-12-04T013605446267 -> 2026-12-04T114912551540 | 1 changed | quiet |
| 2026-12-04 | `remote/com.thewellnesslondon/mcp` | 2026-11-30T150622594236 -> 2026-12-04T114910623042 | 3 changed | quiet |
| 2026-12-04 | `remote/com.quohouse/quo` | 2026-11-23T185455994003 -> 2026-12-04T114910828657 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.switchwize/switchwize-mcp` | 2026-11-30T090508162625 -> 2026-12-04T114906527998 | 1 added | quiet |
| 2026-12-04 | `remote/com.serverscan/mcp` | 2026-11-28T150252237798 -> 2026-12-04T114859145718 | 1 changed, 1 added | quiet |
| 2026-12-04 | `remote/ar.mueblito/mueblito` | 2026-11-17T135651668319 -> 2026-12-04T114859316827 | 8 changed | quiet |
| 2026-12-04 | `remote/com.moedux/financas` | 2026-12-02T033109849757 -> 2026-12-04T114857255880 | 1 added | review |
| 2026-12-04 | `remote/com.martcp/martcp` | 2026-12-04T013602807268 -> 2026-12-04T114855007787 | 7 changed (every tool) | quiet |
| 2026-12-04 | `remote/com.lyra-ui/mcp` | 2026-12-04T013604628916 -> 2026-12-04T114855206914 | 1 changed | quiet |
| 2026-12-04 | `remote/com.patchmcp/patch` | 2026-12-04T013539959702 -> 2026-12-04T114849501350 | 4 changed | quiet |
| 2026-12-04 | `remote/ai.modulos/demo-booking` | 2026-11-27T145534142684 -> 2026-12-04T114845297082 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.Houski/property-data` | 2026-11-26T134707713185 -> 2026-12-04T114843991736 | 2 changed, 1 added | review |
| 2026-12-04 | `remote/studio.gradients/mcp` | 2026-12-04T013536143514 -> 2026-12-04T114832045819 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.junoventures/genesis-social` | 2026-11-09T170305181625 -> 2026-12-04T114829187938 | 3 changed, 2 added | quiet |
| 2026-12-04 | `remote/io.deeplead/deeplead` | 2026-12-04T013558283746 -> 2026-12-04T114824794330 | 10 changed, 1 added | quiet |
| 2026-12-04 | `remote/io.github.EasyGerber/easygerber` | 2026-12-01T031654824058 -> 2026-12-04T114821637757 | 2 changed | quiet |
| 2026-12-04 | `remote/com.choreoff/choreoff` | 2026-11-23T185417719085 -> 2026-12-04T114819964209 | 2 changed | quiet |
| 2026-12-04 | `remote/com.direct-hotels/directory` | 2026-11-29T130141834244 -> 2026-12-04T114818693073 | 1 changed | quiet |
| 2026-12-04 | `remote/ar.com.consignatarias/cattle-market` | 2026-11-21T151126388284 -> 2026-12-04T114814621300 | 4 changed | quiet |
| 2026-12-04 | `remote/dk.afbudsrejser/travel-search` | 2026-12-04T013554587593 -> 2026-12-04T114800299478 | 1 changed | quiet |
| 2026-12-04 | `remote/fi.akkilahdot/travel-search` | 2026-12-04T013532471866 -> 2026-12-04T114758883122 | 1 changed | quiet |
| 2026-12-04 | `remote/com.agrodiler/catalog` | 2026-11-21T151117450194 -> 2026-12-04T114758973085 | 1 changed | quiet |
| 2026-12-04 | `remote/com.withsilex/x402-mcp` | 2026-12-04T013552740998 -> 2026-12-04T114752582580 | 24 changed (every tool) | review |
| 2026-12-04 | `remote/app.workfinds/jobs` | 2026-12-01T031654078129 -> 2026-12-04T114751072836 | 1 changed | quiet |
| 2026-12-04 | `remote/org.windowsticker/window-sticker` | 2026-11-30T150049384442 -> 2026-12-04T114751005681 | 1 changed | review |
| 2026-12-04 | `remote/com.whoreadsthe/agents` | 2026-11-25T150333525473 -> 2026-12-04T114747514737 | 2 changed, 2 added, 2 removed | quiet |
| 2026-12-04 | `remote/com.whatsonmiami/whats-on-miami` | 2026-11-28T150059691088 -> 2026-12-04T114745068189 | 2 changed | quiet |
| 2026-12-04 | `remote/jp.wariwari/wariwari` | 2026-12-03T081204784633 -> 2026-12-04T114736753140 | 8 changed | quiet |
| 2026-12-04 | `remote/com.volt48/agent-door` | 2026-11-23T185333364060 -> 2026-12-04T114731405453 | 3 changed | quiet |
| 2026-12-04 | `remote/com.visdenda/free` | 2026-11-29T160145346278 -> 2026-12-04T114727120197 | 4 changed, 2 added, 7 removed (every tool) | quiet |
| 2026-12-04 | `remote/com.easykmarket.vote/votebox-law` | 2026-11-27T171556200643 -> 2026-12-04T114727145906 | 3 changed | quiet |
| 2026-12-04 | `remote/com.visdenda/public` | 2026-12-04T013527210600 -> 2026-12-04T114723854695 | 6 changed, 11 added, 31 removed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.SecondShotAI/verifylite` | 2026-11-25T150342898997 -> 2026-12-04T114712437722 | 5 changed | quiet |
| 2026-12-04 | `remote/ca.validfile/validfile` | 2026-12-02T032713090202 -> 2026-12-04T114704738771 | 2 changed | quiet |
| 2026-12-04 | `remote/io.github.danbuildss/keldrin` | 2026-12-02T032709193980 -> 2026-12-04T114700424924 | 2 changed | quiet |
| 2026-12-04 | `remote/io.github.cyanheads/unesco-heritage-mcp-server` | 2026-11-23T185307350148 -> 2026-12-04T114700121871 | 8 changed | quiet |
| 2026-12-04 | `remote/io.github.SidneyBissoli/uis-mcp-server` | 2026-10-28T133328600350 -> 2026-12-04T114655307676 | 2 changed | quiet |
| 2026-12-04 | `remote/io.github.cyanheads/uniprot-mcp-server` | 2026-11-23T185325395993 -> 2026-12-04T114654608448 | 6 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.taux-io/twse-mcp` | 2026-11-12T154903877501 -> 2026-12-04T114652029776 | 1 changed | quiet |
| 2026-12-04 | `remote/travel.trip720/trip720` | 2026-11-18T135747692807 -> 2026-12-04T114641518438 | 2 changed | quiet |
| 2026-12-04 | `remote/com.trip1/mcp` | 2026-11-26T135337606632 -> 2026-12-04T114641391434 | 3 changed, 3 added | quiet |
| 2026-12-04 | `remote/com.trendtemplate/templates` | 2026-12-02T032832653648 -> 2026-12-04T114641435200 | 2 changed | quiet |
| 2026-12-04 | `remote/net.transcreva/transcreva` | 2026-11-12T154853650881 -> 2026-12-04T114639603024 | 5 changed, 2 added (every tool) | quiet |
| 2026-12-04 | `remote/io.github.tradinglookup/data` | 2026-11-26T172915349335 -> 2026-12-04T114637008778 | 2 added | quiet |
| 2026-12-04 | `remote/com.sourcefoshan/furniture-tools` | 2026-12-02T032635730268 -> 2026-12-04T114632517822 | 1 added | quiet |
| 2026-12-04 | `remote/com.roasexpert.tools/seo-audit` | 2026-11-29T160108567801 -> 2026-12-04T114632627945 | 1 added | quiet |
| 2026-12-04 | `remote/com.tickerz/tickerz` | 2026-12-04T013539288368 -> 2026-12-04T114620743506 | 4 added | quiet |
| 2026-12-04 | `remote/com.themoneyplays/money-plays` | 2026-12-04T013538304118 -> 2026-12-04T114615891502 | 9 changed (every tool) | quiet |
| 2026-12-04 | `remote/nl.thelistaccess/events` | 2026-11-16T162959598627 -> 2026-12-04T114615680210 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 111027 substantive, 53219 that changed only numbers (a catalogue counter ticking, a date), 1328 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4975 | 4975 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 605 | 605 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 394 | 334 | 60 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| `socialloop.ai` | 298 | 298 | 0 | 0 |
| 13027 other operators | 63065 | 59120 | 3818 | 127 |
