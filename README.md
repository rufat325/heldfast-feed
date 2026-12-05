# MCP server tool changes

Last change observed 2026-12-05T08:35:05+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

166427 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 160090 readings of hosted servers that found their tools changed; 5891 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-05 | `remote/best.opendata.x402/web-intelligence` | 2026-12-04T013745269036 -> 2026-12-05T083506623444 | 47 added | review |
| 2026-12-05 | `remote/io.github.Tomalarrrr/cyclesite-mcp-server` | 2026-12-04T153052741043 -> 2026-12-05T083502580084 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.TMcodingarc/bull-otc` | 2026-12-04T140406260219 -> 2026-12-05T083500366109 | 1 changed, 1 added | quiet |
| 2026-12-05 | `remote/com.bakers-math/mcp` | 2026-12-04T013731002260 -> 2026-12-05T083459807164 | 8 changed | quiet |
| 2026-12-05 | `remote/io.github.dimabalony/whentofly` | 2026-12-04T233826743940 -> 2026-12-05T083457521102 | 1 changed | quiet |
| 2026-12-05 | `remote/ai.whatsupin/events` | 2026-12-04T114314944872 -> 2026-12-05T083455573660 | 7 changed | quiet |
| 2026-12-05 | `remote/com.tradermarketcap/prices` | 2026-12-03T081241386986 -> 2026-12-05T083451023830 | 1 added | quiet |
| 2026-12-05 | `remote/com.thefomite/fomite` | 2026-12-04T013714781432 -> 2026-12-05T083441177549 | 1 changed | quiet |
| 2026-12-05 | `remote/dev.tanod/tanod` | 2026-12-04T233809039528 -> 2026-12-05T083437599930 | 11 changed | quiet |
| 2026-12-05 | `remote/dev.tanod/docs` | 2026-12-04T233809103253 -> 2026-12-05T083437316150 | 2 changed | quiet |
| 2026-12-05 | `remote/com.idosgames/platform` | 2026-12-04T013657424535 -> 2026-12-05T083429018308 | 37 changed, 4 added | quiet |
| 2026-12-05 | `remote/io.github.SidneyBissoli/senado-br-mcp-cloudflare` | 2026-12-04T114036686873 -> 2026-12-05T083426244387 | 69 changed (every tool) | quiet |
| 2026-12-05 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-04T233752329537 -> 2026-12-05T083429860165 | 46 changed, 13 added | quiet |
| 2026-12-05 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-04T233743670093 -> 2026-12-05T083425173032 | 2 changed, 1 added | quiet |
| 2026-12-05 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-04T140256672504 -> 2026-12-05T083419904166 | 1 changed | quiet |
| 2026-12-05 | `remote/com.phantompipe/phantom-pipe` | 2026-12-04T233733513170 -> 2026-12-05T083419029329 | 6 changed | review |
| 2026-12-05 | `remote/com.partstable/mcp` | 2026-12-04T113857085559 -> 2026-12-05T083418652702 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.donofdebt/ouncescout` | 2026-12-04T233726475215 -> 2026-12-05T083416297212 | 2 added | quiet |
| 2026-12-05 | `remote/com.nearfine/books` | 2026-12-04T140238457566 -> 2026-12-05T083415916375 | 2 changed | quiet |
| 2026-12-05 | `remote/io.github.SidneyBissoli/medical-terminologies-mcp` | 2026-12-04T113748311076 -> 2026-12-05T083413059720 | 37 changed (every tool) | quiet |
| 2026-12-05 | `remote/com.raiselens/raise-lens` | 2026-12-04T233706431346 -> 2026-12-05T083409173532 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.nanoodlecom/nanoodle-mcp` | 2026-12-04T233700555568 -> 2026-12-05T083406171328 | 1 changed | review |
| 2026-12-05 | `remote/com.madecheck/madecheck` | 2026-12-04T113543913571 -> 2026-12-05T083405792568 | 1 changed | quiet |
| 2026-12-05 | `remote/com.linkedindataapi/mcp-server.1` | 2026-12-04T113539780725 -> 2026-12-05T083405005711 | 1 added | quiet |
| 2026-12-05 | `remote/io.l3r/mcp` | 2026-12-04T233658080742 -> 2026-12-05T083405116331 | 48 changed (every tool) | quiet |
| 2026-12-05 | `remote/dev.kitscout/kitscout` | 2026-12-04T113534350705 -> 2026-12-05T083404188257 | 1 changed | quiet |
| 2026-12-05 | `remote/com.jojapi/sms-verify` | 2026-12-04T113530995368 -> 2026-12-05T083404149861 | 1 changed | quiet |
| 2026-12-05 | `remote/us.consci/conscius.1` | 2026-12-04T113431926249 -> 2026-12-05T083400748373 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.torsviklabs/contraptify` | 2026-12-04T013558208450 -> 2026-12-05T083402015238 | 4 changed | quiet |
| 2026-12-05 | `remote/ai.autonomad/travel` | 2026-12-03T080313870379 -> 2026-12-05T083359441855 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.qxxx5vyd77-byte/directors-lookbook` | 2026-12-04T233643659998 -> 2026-12-05T083357728619 | 1 changed | quiet |
| 2026-12-05 | `remote/pl.kiedysport/sport` | 2026-12-04T113236220656 -> 2026-12-05T083355925716 | 3 changed | quiet |
| 2026-12-05 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-04T113224246687 -> 2026-12-05T083352812902 | 2 changed | quiet |
| 2026-12-05 | `remote/pl.ilem2/ilem2` | 2026-12-04T233632580980 -> 2026-12-05T083351516871 | 2 changed | quiet |
| 2026-12-05 | `remote/io.github.SidneyBissoli/ibge-br-mcp` | 2026-12-04T113158728783 -> 2026-12-05T083350855948 | 23 changed (every tool) | quiet |
| 2026-12-05 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-04T113148557361 -> 2026-12-05T083349934962 | 2 added | quiet |
| 2026-12-05 | `remote/com.getstandbyhome/be-ready-uk` | 2026-12-04T233623653770 -> 2026-12-05T083347029385 | 2 changed | quiet |
| 2026-12-05 | `remote/ai.duami/intent-exchange` | 2026-12-04T013519657893 -> 2026-12-05T083336921507 | 1 added | quiet |
| 2026-12-05 | `remote/com.xevol/store` | 2026-12-04T114327884355 -> 2026-12-05T083305415493 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.sorzio/sorzio` | 2026-12-03T081341282852 -> 2026-12-05T083302572151 | 2 changed | quiet |
| 2026-12-05 | `remote/design.overflow/mcp` | 2026-12-04T153037273027 -> 2026-12-05T083304566975 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.EasyGerber/easygerber` | 2026-12-04T233859819563 -> 2026-12-05T083300424248 | 5 changed | quiet |
| 2026-12-05 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-04T114241892735 -> 2026-12-05T083259802394 | 3 changed | quiet |
| 2026-12-05 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-12-04T013530469986 -> 2026-12-05T083257188482 | 1 changed | quiet |
| 2026-12-05 | `remote/com.zap-hosting/zapx` | 2026-12-03T081433262039 -> 2026-12-05T083257007906 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.liad142/yedapo` | 2026-12-04T013607428431 -> 2026-12-05T083257009712 | 2 changed (every tool) | quiet |
| 2026-12-05 | `remote/com.uicapsule/components` | 2026-12-04T114928579828 -> 2026-12-05T083255681480 | 1 changed | quiet |
| 2026-12-05 | `remote/io.github.FALAK097/waitlyze` | 2026-12-04T013531641345 -> 2026-12-05T083258260560 | 68 changed (every tool) | quiet |
| 2026-12-05 | `remote/ai.vizoo/vizooai` | 2026-12-04T233829911630 -> 2026-12-05T083255869315 | 3 changed, 4 added | quiet |
| 2026-12-05 | `remote/com.moedux/financas` | 2026-12-04T233804103778 -> 2026-12-05T083254123279 | 2 changed, 4 added | review |
| 2026-12-05 | `remote/ai.makeviral/makeviral` | 2026-12-03T081324601038 -> 2026-12-05T083252302025 | 8 changed, 9 added | review |
| 2026-12-05 | `remote/kr.co.donginchurch/dongin-sermons` | 2026-12-04T153248564690 -> 2026-12-05T083253748394 | 2 added | quiet |
| 2026-12-05 | `remote/io.trueinterview/trueinterview` | 2026-12-03T081207288093 -> 2026-12-05T083251551620 | 3 changed | quiet |
| 2026-12-05 | `remote/com.visdenda/public` | 2026-12-04T140316299155 -> 2026-12-05T083253185216 | 1 changed | quiet |
| 2026-12-05 | `remote/com.enhancedint/es-luxury` | 2026-12-04T112731429568 -> 2026-12-05T083257357777 | 2 changed | quiet |
| 2026-12-05 | `remote/io.github.TokyoFuturo/tokyo-futuro` | 2026-12-04T013531359235 -> 2026-12-05T083251963346 | 8 added | quiet |
| 2026-12-05 | `remote/fr.capepartners/cape-exchange` | 2026-12-04T233757227743 -> 2026-12-05T083250384150 | 1 changed | quiet |
| 2026-12-05 | `remote/dev.fly.switch402/switch402` | 2026-12-04T233813044275 -> 2026-12-05T083246898899 | 6 changed, 1 added, 22 removed | quiet |
| 2026-12-05 | `remote/jp.wariwari/wariwari` | 2026-12-04T114736753140 -> 2026-12-05T083244484330 | 2 changed | quiet |
| 2026-12-05 | `remote/io.github.cnghockey/sats4ai` | 2026-12-04T233758680106 -> 2026-12-05T083242706595 | 3 changed | review |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 111804 substantive, 53292 that changed only numbers (a catalogue counter ticking, a date), 1331 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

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
| `socialloop.ai` | 302 | 302 | 0 | 0 |
| 13087 other operators | 63911 | 59890 | 3891 | 130 |
