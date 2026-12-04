# MCP server tool changes

Last change observed 2026-12-04T15:40:22+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

165869 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 159532 readings of hosted servers that found their tools changed; 5861 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-04 | `remote/com.yomachichi/shop` | 2026-11-11T150106601993 -> 2026-12-04T154023044981 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.Fizzl13/x402-doctor` | 2026-11-29T130540769174 -> 2026-12-04T154009256689 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.renderedfits/open-data` | 2026-12-02T033028888295 -> 2026-12-04T153939536524 | 1 added | quiet |
| 2026-12-04 | `remote/com.gatherhq.www/agent-ratings` | 2026-10-26T133646502844 -> 2026-12-04T153837802618 | 2 changed, 1 added | quiet |
| 2026-12-04 | `remote/com.theresanaiforthat/taaft` | 2026-11-09T165941067885 -> 2026-12-04T153556663955 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.Nero-Engine/spark-pack` | 2026-12-03T081032844247 -> 2026-12-04T153434822088 | 1 added | quiet |
| 2026-12-04 | `remote/uk.co.trailersite/trailersite` | 2026-12-04T114927330821 -> 2026-12-04T153418709726 | 2 changed | quiet |
| 2026-12-04 | `remote/com.moedux/financas` | 2026-12-04T114857255880 -> 2026-12-04T153333581151 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.Nero-Engine/self-storage-pack` | 2026-12-02T221024264001 -> 2026-12-04T153327282393 | 1 added | quiet |
| 2026-12-04 | `remote/wiki.rust/rust-wiki` | 2026-12-02T032459932021 -> 2026-12-04T153259540732 | 1 changed | quiet |
| 2026-12-04 | `remote/ai.frontierdesk/desk` | 2026-12-02T033055089442 -> 2026-12-04T153256668514 | 1 changed | quiet |
| 2026-12-04 | `remote/land.compose.routepot/routepot` | 2026-11-27T144857695117 -> 2026-12-04T153253904230 | 2 added | review |
| 2026-12-04 | `remote/com.eco-shades/store` | 2026-11-23T185421448565 -> 2026-12-04T153249152921 | 3 changed | quiet |
| 2026-12-04 | `remote/kr.co.donginchurch/dongin-sermons` | 2026-12-03T081250668931 -> 2026-12-04T153248564690 | 1 changed | quiet |
| 2026-12-04 | `remote/fr.capepartners/cape-exchange` | 2026-11-22T073146603456 -> 2026-12-04T153225783653 | 1 changed | quiet |
| 2026-12-04 | `remote/com.socialfaktory/mcp` | 2026-11-13T013222270673 -> 2026-12-04T153149265425 | 21 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.omarelmenoufy/pricemend` | 2026-11-16T162757107084 -> 2026-12-04T153127999944 | 2 added | quiet |
| 2026-12-04 | `remote/com.onecoworking.www/mcp` | 2026-11-24T170215112811 -> 2026-12-04T153131324089 | 2 changed | quiet |
| 2026-12-04 | `remote/com.vesremont/store` | 2026-12-02T221044025488 -> 2026-12-04T153122463836 | 3 changed | quiet |
| 2026-12-04 | `remote/com.herbertandphyllis/mcp` | 2026-12-04T013733965636 -> 2026-12-04T153107159327 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.upforge-dev/upforge` | 2026-10-17T060358822956 -> 2026-12-04T153104269219 | 5 changed | quiet |
| 2026-12-04 | `remote/ro.fisaedu/fise-de-lucru` | 2026-11-25T175023410482 -> 2026-12-04T153100730997 | 1 changed | quiet |
| 2026-12-04 | `remote/com.followontours/cricket-travel` | 2026-11-09T170234160713 -> 2026-12-04T153102086113 | 1 changed | quiet |
| 2026-12-04 | `remote/app.designmdpro/designmdpro` | 2026-11-29T130458564498 -> 2026-12-04T153052458620 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.Tomalarrrr/cyclesite-mcp-server` | 2026-12-04T114350647210 -> 2026-12-04T153052741043 | 2 changed | quiet |
| 2026-12-04 | `remote/com.theprotoclinical/commerce` | 2026-11-11T150145153753 -> 2026-12-04T153049013861 | 3 changed | quiet |
| 2026-12-04 | `remote/com.trucehq/truce` | 2026-11-30T145931701084 -> 2026-12-04T153041953861 | 3 changed, 1 added | quiet |
| 2026-12-04 | `remote/fun.trnch/trnch-elysium` | 2026-12-03T081116012391 -> 2026-12-04T153042721376 | 1 added | quiet |
| 2026-12-04 | `remote/uk.co.boatsite/boatsite` | 2026-12-04T114341331364 -> 2026-12-04T153039691996 | 2 changed | quiet |
| 2026-12-04 | `remote/design.overflow/mcp` | 2026-12-04T013541588447 -> 2026-12-04T153037273027 | 2 changed | quiet |
| 2026-12-04 | `remote/com.othermindset/campus` | 2026-12-04T113728547307 -> 2026-12-04T153026085387 | 1 changed | quiet |
| 2026-12-04 | `remote/studio.gradients/mcp` | 2026-12-04T140325667437 -> 2026-12-04T153018810666 | 1 changed | quiet |
| 2026-12-04 | `remote/com.wherbi/shopping` | 2026-11-30T090738527350 -> 2026-12-04T153012048587 | 3 changed | quiet |
| 2026-12-04 | `remote/art.atelierlumin/commerce` | 2026-11-16T163139584233 -> 2026-12-04T152952760224 | 3 changed | quiet |
| 2026-12-04 | `remote/com.taranirnay/tara-nirnay` | 2026-12-04T013536086797 -> 2026-12-04T152942229701 | 1 added | quiet |
| 2026-12-04 | `remote/com.dharmikvibes/wellness` | 2026-11-18T161840686958 -> 2026-12-04T152934072132 | 3 changed | quiet |
| 2026-12-04 | `remote/app.usesnippet/snippet` | 2026-11-30T090726775732 -> 2026-12-04T152929944191 | 2 changed | quiet |
| 2026-12-04 | `remote/md.mostlyright/datasets` | 2026-12-04T013439496543 -> 2026-12-04T152919254780 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-04T013525668107 -> 2026-12-04T152913915506 | 1 changed | quiet |
| 2026-12-04 | `remote/com.modmillennialdesigns/modmillennialdesigns` | 2026-11-11T145336728329 -> 2026-12-04T152913051362 | 3 changed | quiet |
| 2026-12-04 | `remote/com.midasiteurope/civil-nx` | 2026-12-04T140200015140 -> 2026-12-04T152900595867 | 10 changed | quiet |
| 2026-12-04 | `remote/io.github.spree/ecommerce-docs` | 2026-12-04T114515676983 -> 2026-12-04T152859162101 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.Nero-Engine/mechanics-pack` | 2026-12-02T220943101237 -> 2026-12-04T152848860498 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.echochaofan/snapfolda-ucp-mcp` | 2026-11-23T185114259322 -> 2026-12-04T152843044203 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.Nero-Engine/tree-surgeon-pack` | 2026-12-02T221042843442 -> 2026-12-04T152842144971 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.Nero-Engine/site-pack` | 2026-12-03T080938191295 -> 2026-12-04T152827633179 | 1 added | quiet |
| 2026-12-04 | `remote/com.usemuro/paint-colors` | 2026-11-07T132906025380 -> 2026-12-04T152815089055 | 8 changed (every tool) | quiet |
| 2026-12-04 | `remote/com.testedmcp/testedmcp` | 2026-10-26T133354772696 -> 2026-12-04T152802827827 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.benthepythondev00/socialblade-creator-stats` | 2026-11-27T144825247199 -> 2026-12-04T152737295997 | 5 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.geonode/scraper` | 2026-11-28T145752978195 -> 2026-12-04T152736542223 | 5 changed | quiet |
| 2026-12-04 | `remote/io.github.JacobiusMakes/stienhardt-store` | 2026-11-11T145858045870 -> 2026-12-04T152733295491 | 3 changed | quiet |
| 2026-12-04 | `remote/sk.rybarstvo/portal` | 2026-11-25T105609878180 -> 2026-12-04T152801083653 | 13 changed (every tool) | quiet |
| 2026-12-04 | `remote/co.roterminal/roterminal` | 2026-11-29T225649541983 -> 2026-12-04T152714520619 | 1 removed | quiet |
| 2026-12-04 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-04T140250822103 -> 2026-12-04T152711992255 | 1 changed | quiet |
| 2026-12-04 | `remote/com.smarterdividends/dividends` | 2026-12-04T013505047931 -> 2026-12-04T152706642331 | 4 changed | quiet |
| 2026-12-04 | `remote/io.github.robertisaak/nepternship` | 2026-12-04T140147904206 -> 2026-12-04T152636079546 | 3 changed | quiet |
| 2026-12-04 | `remote/app.sallim/korea-realty` | 2026-12-02T221009090937 -> 2026-12-04T152636754279 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.kfx2026/sanyu-research` | 2026-12-02T032330266940 -> 2026-12-04T152636488393 | 2 added | quiet |
| 2026-12-04 | `remote/com.radarbg/radar-tools` | 2026-12-04T140222157049 -> 2026-12-04T152628735799 | 1 changed | quiet |
| 2026-12-04 | `remote/com.searchfragments/search-fragments` | 2026-11-15T142333015599 -> 2026-12-04T152625421551 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 111300 substantive, 53239 that changed only numbers (a catalogue counter ticking, a date), 1330 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4977 | 4977 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 605 | 605 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 394 | 334 | 60 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| `restplass.no` | 308 | 8 | 0 | 300 |
| `socialloop.ai` | 300 | 300 | 0 | 0 |
| 13060 other operators | 63356 | 59389 | 3838 | 129 |
