# MCP server tool changes

Last change observed 2026-11-30T15:06:48+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 18238 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 43073 hosted endpoints (read daily, and every four hours while they keep changing).

154886 changes to a tool definition: 5988 npm releases (5742 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 148898 readings of hosted servers that found their tools changed; 5442 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-11-30 | `remote/app.zolvaagent/zolva` | 2026-11-18T080332487107 -> 2026-11-30T150651352385 | 1 added | quiet |
| 2026-11-30 | `remote/com.zacharyr0th/public` | 2026-11-07T133749371996 -> 2026-11-30T150643732308 | 1 changed, 2 added | quiet |
| 2026-11-30 | `remote/io.github.greatscottatl/x402-cluster` | 2026-11-24T050411177490 -> 2026-11-30T150630308162 | 6 changed (every tool) | quiet |
| 2026-11-30 | `remote/com.yazilimkocu/erp` | 2026-11-28T150316776204 -> 2026-11-30T150627941687 | 1 added | quiet |
| 2026-11-30 | `remote/com.yazilimkocu/crm` | 2026-11-28T150316989319 -> 2026-11-30T150627616425 | 1 added | quiet |
| 2026-11-30 | `remote/uk.co.whatproperty/calculators` | 2026-11-23T185605223657 -> 2026-11-30T150625576435 | 1 added | quiet |
| 2026-11-30 | `remote/com.thewellnesslondon/mcp` | 2026-11-23T185558076698 -> 2026-11-30T150622594236 | 1 added | quiet |
| 2026-11-30 | `remote/io.github.imokokok/insight-oracle` | 2026-11-16T163222839722 -> 2026-11-30T150523198250 | 1 changed, 1 removed | quiet |
| 2026-11-30 | `remote/com.motorsingh/used-cars` | 2026-11-16T163219166982 -> 2026-11-30T150515048571 | 1 added | quiet |
| 2026-11-30 | `remote/de.mapumi/wunschzettel` | 2026-11-18T135851897100 -> 2026-11-30T150502057259 | 1 changed | quiet |
| 2026-11-30 | `remote/net.jpbiz/japan-business-trip` | 2026-11-30T090506782623 -> 2026-11-30T150450436673 | 3 changed (every tool) | quiet |
| 2026-11-30 | `remote/studio.gradients/mcp` | 2026-11-30T090505394271 -> 2026-11-30T150431618012 | 1 changed | quiet |
| 2026-11-30 | `remote/co.yougame/yougame` | 2026-11-24T050401406513 -> 2026-11-30T150412515552 | 7 changed, 1 added | quiet |
| 2026-11-30 | `remote/io.github.wyroapi/wyro.1` | 2026-11-23T185518384046 -> 2026-11-30T150355597618 | 1 changed, 2 added | quiet |
| 2026-11-30 | `remote/com.yazilimkocu/ajan` | 2026-11-28T150235532207 -> 2026-11-30T150353931203 | 1 added | quiet |
| 2026-11-30 | `remote/fi.akkilahdot/travel-search` | 2026-11-30T090503323332 -> 2026-11-30T150343516069 | 1 changed | quiet |
| 2026-11-30 | `remote/app.workfinds/jobs` | 2026-11-02T163612386055 -> 2026-11-30T150334454236 | 3 changed | quiet |
| 2026-11-30 | `remote/uk.co.trailersite/trailersite` | 2026-11-16T163343301313 -> 2026-11-30T150326647477 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.AKzar1el/mcp-web-validator` | 2026-11-22T104302658557 -> 2026-11-30T150309951746 | 4 changed | quiet |
| 2026-11-30 | `remote/com.zeroclickz/zeroclickz` | 2026-11-19T123813037296 -> 2026-11-30T150259102102 | 71 changed (every tool) | quiet |
| 2026-11-30 | `remote/com.visdenda/public` | 2026-11-30T090504873239 -> 2026-11-30T150301287527 | 9 changed, 4 removed | quiet |
| 2026-11-30 | `remote/com.starcovery/mcp` | 2026-11-26T004446788711 -> 2026-11-30T150255288634 | 1 changed, 8 added, 3 removed | quiet |
| 2026-11-30 | `remote/com.youspot/youspot` | 2026-11-25T110454452920 -> 2026-11-30T150254091937 | 3 changed | quiet |
| 2026-11-30 | `remote/com.xsdhub/validation` | 2026-11-09T170230323538 -> 2026-11-30T150251421190 | 8 changed (every tool) | quiet |
| 2026-11-30 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-11-29T160627101324 -> 2026-11-30T150250425032 | 1 changed | quiet |
| 2026-11-30 | `remote/com.xevol/store` | 2026-11-16T163410630195 -> 2026-11-30T150249638036 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.jimmybr-PDX/rugradar` | 2026-11-27T091042681235 -> 2026-11-30T150245840116 | 2 changed | quiet |
| 2026-11-30 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/fx-rates-news-weather-data` | 2026-11-18T135932929188 -> 2026-11-30T150244349402 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.kushkillerjsixx66/vara-mcp-server` | 2026-11-27T214237198750 -> 2026-11-30T150246992273 | 2 changed | quiet |
| 2026-11-30 | `remote/com.yazilimkocu/pazaryeri` | 2026-11-28T150422196243 -> 2026-11-30T150243415503 | 1 added | quiet |
| 2026-11-30 | `remote/com.riskcovery/mcp` | 2026-11-25T174753462029 -> 2026-11-30T150236033696 | 1 added | quiet |
| 2026-11-30 | `remote/no.restplass/travel-search` | 2026-11-30T090508637459 -> 2026-11-30T150233808250 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.michaelvereb/referralcodelink` | 2026-11-16T163324530157 -> 2026-11-30T150233017185 | 5 changed (every tool) | quiet |
| 2026-11-30 | `remote/cn.tandiu/data` | 2026-11-25T110434995041 -> 2026-11-30T150232690565 | 1 changed | quiet |
| 2026-11-30 | `remote/gg.unicum/wot-stats` | 2026-11-26T085954890985 -> 2026-11-30T150229923085 | 6 added | quiet |
| 2026-11-30 | `remote/io.github.amvaleh/kadro-mcp-server` | 2026-09-28T142401438027 -> 2026-11-30T150227080790 | 3 changed | quiet |
| 2026-11-30 | `remote/pl.podziemieanalityczne/dane` | 2026-11-27T145218852287 -> 2026-11-30T150224402735 | 1 changed | quiet |
| 2026-11-30 | `remote/com.quailos/quailos` | 2026-11-02T163919651326 -> 2026-11-30T150215370260 | 5 added | quiet |
| 2026-11-30 | `remote/com.notacompany/newsletter` | 2026-11-27T145354770979 -> 2026-11-30T150208999707 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.Schoasch/backtesting-arena` | 2026-11-28T150013273687 -> 2026-11-30T150204858624 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.TGS-checker/tracecheck` | 2026-11-29T160552323130 -> 2026-11-30T150201805520 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.trabotpro/trabot-intel` | 2026-11-23T185303515219 -> 2026-11-30T150202324602 | 8 changed (every tool) | review |
| 2026-11-30 | `remote/io.github.Mapsdata-io/mapsdata` | 2026-11-22T104628428925 -> 2026-11-30T150200773288 | 2 changed | quiet |
| 2026-11-30 | `remote/io.linkjolt/linkjolt` | 2026-11-25T110405722270 -> 2026-11-30T150158623821 | 2 changed | quiet |
| 2026-11-30 | `remote/com.todayinabq/abq` | 2026-11-24T170117986202 -> 2026-11-30T150153283346 | 1 added | review |
| 2026-11-30 | `remote/io.github.JcJamet/ia-qa-data` | 2026-11-23T185311031014 -> 2026-11-30T150150018903 | 2 changed | quiet |
| 2026-11-30 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-11-30T090528549938 -> 2026-11-30T150145266827 | 2 changed | quiet |
| 2026-11-30 | `remote/com.filemyscorp/s-corp-election` | 2026-11-16T163305463666 -> 2026-11-30T150139097666 | 2 changed, 2 added | quiet |
| 2026-11-30 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-11-29T135154923904 -> 2026-11-30T150137163948 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.snefhew/cratedrop` | 2026-11-02T163848448738 -> 2026-11-30T150130519925 | 1 changed | quiet |
| 2026-11-30 | `remote/io.github.Portuno/corruptopolis` | 2026-11-15T115734865262 -> 2026-11-30T150128967048 | 9 changed (every tool) | quiet |
| 2026-11-30 | `remote/mx.techstore/catalog` | 2026-11-26T172834773632 -> 2026-11-30T150125111475 | 1 added | quiet |
| 2026-11-30 | `remote/io.deeplead/deeplead` | 2026-11-29T014334879005 -> 2026-11-30T150117219713 | 1 changed | quiet |
| 2026-11-30 | `remote/com.businessratechecker/mcp` | 2026-11-26T004443421623 -> 2026-11-30T150126913496 | 1 changed | quiet |
| 2026-11-30 | `remote/de.mapumi/wunschzettel.1` | 2026-11-23T185231560397 -> 2026-11-30T150102126592 | 1 changed | quiet |
| 2026-11-30 | `remote/com.andque/agent-data` | 2026-11-29T225735862863 -> 2026-11-30T150059066556 | 18 changed (every tool) | quiet |
| 2026-11-30 | `remote/dk.afbudsrejser/travel-search` | 2026-11-30T090506266017 -> 2026-11-30T150056709390 | 1 changed | quiet |
| 2026-11-30 | `remote/com.withpanta/panta` | 2026-11-18T135713277377 -> 2026-11-30T150053362568 | 1 changed | quiet |
| 2026-11-30 | `remote/com.withsilex/x402-mcp` | 2026-11-25T034957494211 -> 2026-11-30T150050083512 | 1 changed, 1 added | review |
| 2026-11-30 | `remote/org.windowsticker/window-sticker` | 2026-11-21T014813477791 -> 2026-11-30T150049384442 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 102619 substantive, 50968 that changed only numbers (a catalogue counter ticking, a date), 1299 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 86087 | 38606 | 47481 | 0 |
| `a2awire.com` | 4643 | 4643 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 583 | 583 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 404 | 404 | 0 | 0 |
| `revmesh2074.workers.dev` | 388 | 328 | 60 | 0 |
| `sistaminuten.se` | 303 | 8 | 0 | 295 |
| `afbudsrejser.dk` | 302 | 8 | 0 | 294 |
| `akkilahdot.fi` | 302 | 8 | 0 | 294 |
| `restplass.no` | 302 | 8 | 0 | 294 |
| `socialloop.ai` | 292 | 292 | 0 | 0 |
| 12255 other operators | 58371 | 54822 | 3427 | 122 |
