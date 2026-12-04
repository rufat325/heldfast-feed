# MCP server tool changes

Last change observed 2026-12-04T14:04:04+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

165700 changes to a tool definition: 6330 npm releases (6084 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 159370 readings of hosted servers that found their tools changed; 5858 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-04 | `remote/io.github.TMcodingarc/bull-otc` | 2026-12-02T221427615773 -> 2026-12-04T140406260219 | 2 added | quiet |
| 2026-12-04 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-04T114304405007 -> 2026-12-04T140359104602 | 1 changed | quiet |
| 2026-12-04 | `remote/xyz.vigfox/vigfox` | 2026-12-04T114256981966 -> 2026-12-04T140354396024 | 2 changed | quiet |
| 2026-12-04 | `remote/com.tryrankwise/rankwise` | 2026-12-04T114227891317 -> 2026-12-04T140348318961 | 22 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/docs` | 2026-12-04T114139758261 -> 2026-12-04T140337505854 | 3 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/agents` | 2026-12-03T081200315074 -> 2026-12-04T140336858231 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/tanod` | 2026-12-04T114141370787 -> 2026-12-04T140337746968 | 10 changed | quiet |
| 2026-12-04 | `remote/studio.gradients/mcp` | 2026-12-04T114832045819 -> 2026-12-04T140325667437 | 1 changed | quiet |
| 2026-12-04 | `remote/com.signalaf/contribution-exchange` | 2026-12-02T221353386603 -> 2026-12-04T140343416614 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.imokokok/insight` | 2026-12-04T114303585065 -> 2026-12-04T140327347780 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.Mapsdata-io/mapsdata` | 2026-12-04T114253563620 -> 2026-12-04T140321109743 | 5 changed, 3 added | review |
| 2026-12-04 | `remote/com.caelaralabs/seo` | 2026-12-04T013653143342 -> 2026-12-04T140320405746 | 1 changed | quiet |
| 2026-12-04 | `remote/com.lyra-ui/mcp` | 2026-12-04T114855206914 -> 2026-12-04T140318358650 | 4 changed | quiet |
| 2026-12-04 | `remote/io.github.jgmale123/blockchainiq-x402-remote` | 2026-12-03T081315842857 -> 2026-12-04T140315815505 | 1 changed | quiet |
| 2026-12-04 | `remote/com.visdenda/public` | 2026-12-04T114723854695 -> 2026-12-04T140316299155 | 1 changed | quiet |
| 2026-12-04 | `remote/com.vibe-fixer/vibefix` | 2026-12-04T114140521311 -> 2026-12-04T140309539449 | 9 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.filipmihajlov/proceni` | 2026-12-02T032820282398 -> 2026-12-04T140308419012 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.Nero-Engine/removals-pack` | 2026-12-02T221339191882 -> 2026-12-04T140306032900 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-04T113952925233 -> 2026-12-04T140305736354 | 3 changed | quiet |
| 2026-12-04 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-04T013642905837 -> 2026-12-04T140304117738 | 14 changed (every tool) | quiet |
| 2026-12-04 | `remote/dev.tanod/text` | 2026-12-04T114550258624 -> 2026-12-04T140300939357 | 1 changed | quiet |
| 2026-12-04 | `remote/cc.thecolony/mcp-server` | 2026-12-04T114050920763 -> 2026-12-04T140258876688 | 2 changed | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-04T113919594815 -> 2026-12-04T140256672504 | 1 added | quiet |
| 2026-12-04 | `remote/com.phantompipe/phantom-pipe` | 2026-12-04T013633646408 -> 2026-12-04T140253464301 | 1 added | quiet |
| 2026-12-04 | `remote/org.thewileyrule/public` | 2026-12-04T013539358052 -> 2026-12-04T140253100321 | 1 changed | quiet |
| 2026-12-04 | `remote/com.themoneyplays/money-plays` | 2026-12-04T114615891502 -> 2026-12-04T140251192528 | 9 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-04T114458027325 -> 2026-12-04T140250822103 | 1 changed | quiet |
| 2026-12-04 | `remote/com.caelaralabs/social` | 2026-12-04T013520047657 -> 2026-12-04T140249006041 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/ml` | 2026-12-04T114553580716 -> 2026-12-04T140249440206 | 2 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/chain` | 2026-12-04T114552498543 -> 2026-12-04T140248993438 | 2 changed | quiet |
| 2026-12-04 | `remote/io.github.QDThead/signal-lab` | 2026-12-04T013501773766 -> 2026-12-04T140246004328 | 1 changed | quiet |
| 2026-12-04 | `remote/com.status-social/status-social` | 2026-12-02T032706946242 -> 2026-12-04T140242363934 | 3 changed, 8 added (every tool) | quiet |
| 2026-12-04 | `remote/network.moonbeam.next/api-onesource-io` | 2026-12-04T113818768336 -> 2026-12-04T140239430252 | 1 added, 1 removed | quiet |
| 2026-12-04 | `remote/com.nearfine/books` | 2026-12-04T013622448159 -> 2026-12-04T140238457566 | 2 changed | quiet |
| 2026-12-04 | `remote/now.salesjobs/mcp` | 2026-12-02T221019916641 -> 2026-12-04T140235496140 | 1 changed | quiet |
| 2026-12-04 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-04T114314427325 -> 2026-12-04T140235479022 | 19 changed | review |
| 2026-12-04 | `remote/dev.minerals/minerals` | 2026-12-04T013618473346 -> 2026-12-04T140232648457 | 1 changed | quiet |
| 2026-12-04 | `remote/tech.recoup-iq/uk-company-facts` | 2026-12-04T113837997413 -> 2026-12-04T140229511205 | 6 changed | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/google-maps-business-leads` | 2026-12-04T114213379840 -> 2026-12-04T140226902844 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.PhoenixClaw01/phoenix-collective` | 2026-12-02T032212727031 -> 2026-12-04T140226164051 | 1 changed, 1 removed | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/ai-brand-visibility` | 2026-12-04T113804202698 -> 2026-12-04T140223238931 | 1 added | quiet |
| 2026-12-04 | `remote/com.radarbg/radar-tools` | 2026-12-04T114259932949 -> 2026-12-04T140222157049 | 2 changed, 5 added | quiet |
| 2026-12-04 | `remote/com.patriacitizenship/citizenship` | 2026-12-02T032252945850 -> 2026-12-04T140218606735 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.richardsolomou/praetorium` | 2026-12-04T114226868281 -> 2026-12-04T140218529406 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/page-time-machine` | 2026-12-04T114219550672 -> 2026-12-04T140215426706 | 1 added | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/multi-engine-web-search` | 2026-12-04T114220292423 -> 2026-12-04T140215583202 | 1 added | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/google-trends-scraper` | 2026-12-04T114219395230 -> 2026-12-04T140214852789 | 1 added | quiet |
| 2026-12-04 | `remote/dev.workers.pomlabs.pom-data-api/pomlabs-social-data` | 2026-12-04T114218575502 -> 2026-12-04T140213830369 | 1 added | quiet |
| 2026-12-04 | `remote/io.github.mohamedwael201193/payonce-check-payee` | 2026-12-04T114147135377 -> 2026-12-04T140208196914 | 1 changed | quiet |
| 2026-12-04 | `remote/com.paiddev/latent-space` | 2026-12-04T114139470371 -> 2026-12-04T140208462779 | 5 changed, 9 added, 41 removed (every tool) | review |
| 2026-12-04 | `remote/uk.minia2a/minia2a-mcp-remote` | 2026-12-04T013427647699 -> 2026-12-04T140204905412 | 7 added | quiet |
| 2026-12-04 | `remote/ec.advise/herramientas-ecuador` | 2026-12-04T113331018161 -> 2026-12-04T140203831765 | 1 added | quiet |
| 2026-12-04 | `remote/com.midasiteurope/civil-nx` | 2026-12-04T013436671477 -> 2026-12-04T140200015140 | 3 changed | quiet |
| 2026-12-04 | `remote/co.zindies/zindies` | 2026-12-04T113616218878 -> 2026-12-04T140158304395 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.mikaveh-co/mikaveh-co` | 2026-12-02T220941230784 -> 2026-12-04T140154430051 | 1 changed | quiet |
| 2026-12-04 | `remote/com.serpzilla/mcp` | 2026-12-02T031908200279 -> 2026-12-04T140155190829 | 1 changed | quiet |
| 2026-12-04 | `remote/com.caelaralabs/media` | 2026-12-04T013439343811 -> 2026-12-04T140153049399 | 1 changed | quiet |
| 2026-12-04 | `remote/store.section/section-store` | 2026-12-03T080346721800 -> 2026-12-04T140152836453 | 5 changed | quiet |
| 2026-12-04 | `remote/com.onrender.kestrova-api/kestrova` | 2026-12-04T013544956191 -> 2026-12-04T140152113541 | 1 changed | quiet |
| 2026-12-04 | `remote/app.screenbird/screenbird` | 2026-12-04T113525090406 -> 2026-12-04T140151899034 | 1 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 111141 substantive, 53230 that changed only numbers (a catalogue counter ticking, a date), 1329 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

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
| `socialloop.ai` | 299 | 299 | 0 | 0 |
| 13039 other operators | 63190 | 59233 | 3829 | 128 |
