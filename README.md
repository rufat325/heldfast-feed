# MCP server tool changes

Last change observed 2026-12-02T22:14:44+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

159049 changes to a tool definition: 6096 npm releases (5850 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 152953 readings of hosted servers that found their tools changed; 5594 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-02 | `remote/com.qconsultai/qconsul-booking` | 2026-12-02T032907785638 -> 2026-12-02T221446318560 | 1 removed | quiet |
| 2026-12-02 | `remote/com.spawndra/genesis-tools` | 2026-12-02T032859145432 -> 2026-12-02T221445625626 | 5 added, 1 removed | review |
| 2026-12-02 | `remote/xyz.quantumatlas/white-label-exchange` | 2026-12-02T032856871029 -> 2026-12-02T221443899614 | 2 changed, 1 added | quiet |
| 2026-12-02 | `remote/dev.workers.x402-bazaar-rank-worker.x402-bazaar-rank/email-uptime-web-reader` | 2026-12-02T032853440055 -> 2026-12-02T221445739789 | 2 removed | quiet |
| 2026-12-02 | `remote/com.yachtversicherung-vergleich/nammert-versicherungsmakler` | 2026-12-02T032853023217 -> 2026-12-02T221442623597 | 1 changed | quiet |
| 2026-12-02 | `remote/com.vibedgames/platform` | 2026-12-02T032849245666 -> 2026-12-02T221442537048 | 3 added | quiet |
| 2026-12-02 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-02T032842356418 -> 2026-12-02T221441618087 | 6 changed (every tool) | quiet |
| 2026-12-02 | `remote/io.taifoon/coordination-layer.1` | 2026-12-02T032839280732 -> 2026-12-02T221440306930 | 2 changed | review |
| 2026-12-02 | `remote/se.sistaminuten/travel-search` | 2026-12-02T032830540931 -> 2026-12-02T221439597041 | 1 changed | quiet |
| 2026-12-02 | `remote/com.entangleeq/pay-transparency` | 2026-12-02T032815645491 -> 2026-12-02T221437695248 | 2 changed | quiet |
| 2026-12-02 | `remote/org.omenz.www/agent-tools` | 2026-12-01T031728513980 -> 2026-12-02T221434957911 | 5 added | review |
| 2026-12-02 | `remote/de.overfit/overfit` | 2026-11-30T145702702225 -> 2026-12-02T221436509062 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.sharkey1982/moatshark` | 2026-12-02T032807483624 -> 2026-12-02T221435206471 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.nirarazi/lifestory-ai` | 2026-12-02T032800975717 -> 2026-12-02T221432720306 | 2 changed, 1 added | quiet |
| 2026-12-02 | `remote/io.github.thsololaki-byte/grafika-tbilisi` | 2026-12-02T032751889484 -> 2026-12-02T221430200089 | 3 changed | quiet |
| 2026-12-02 | `remote/com.herbertandphyllis/mcp` | 2026-12-02T032757654961 -> 2026-12-02T221430852550 | 1 changed | quiet |
| 2026-12-02 | `remote/io.github.TMcodingarc/bull-otc` | 2026-12-02T032730296422 -> 2026-12-02T221427615773 | 5 changed, 2 added | quiet |
| 2026-12-02 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-02T032734129155 -> 2026-12-02T221428417563 | 1 changed, 1 added | quiet |
| 2026-12-02 | `remote/com.worldofcine/movie-discovery` | 2026-12-02T032711521478 -> 2026-12-02T221424251582 | 9 changed (every tool) | quiet |
| 2026-12-02 | `remote/com.anchorterminal/anchor-terminal` | 2026-12-01T031724573687 -> 2026-12-02T221425290540 | 2 changed | quiet |
| 2026-12-02 | `remote/com.wintraits/wintraits` | 2026-12-02T032700800497 -> 2026-12-02T221423882700 | 21 changed (every tool) | quiet |
| 2026-12-02 | `remote/io.github.integrarobot/whyhumanoid` | 2026-12-02T032656628518 -> 2026-12-02T221423093045 | 1 changed, 4 added | quiet |
| 2026-12-02 | `remote/ai.whatsupin/events` | 2026-12-02T032653486705 -> 2026-12-02T221421820746 | 5 changed | quiet |
| 2026-12-02 | `remote/com.westorangelabs/public-record` | 2026-12-02T032651532120 -> 2026-12-02T221421828361 | 2 added | quiet |
| 2026-12-02 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-02T032636778409 -> 2026-12-02T221421760096 | 1 changed | quiet |
| 2026-12-02 | `remote/xyz.vigfox/vigfox` | 2026-12-02T032627800553 -> 2026-12-02T221419217277 | 3 changed, 5 added | quiet |
| 2026-12-02 | `remote/com.viraloutliers/viral-outliers` | 2026-12-02T032629913704 -> 2026-12-02T221419322466 | 2 changed, 1 added | quiet |
| 2026-12-02 | `remote/com.vet402/vet402` | 2026-11-30T090730683533 -> 2026-12-02T221418593755 | 8 changed (every tool) | quiet |
| 2026-12-02 | `remote/io.github.JJordPy/official-records-hub` | 2026-12-02T032600318116 -> 2026-12-02T221415233690 | 1 changed, 3 added | review |
| 2026-12-02 | `remote/com.tooltattle/reviews` | 2026-12-02T032537877406 -> 2026-12-02T221411794665 | 1 changed | quiet |
| 2026-12-02 | `remote/com.timeofmeeting/time-of-meeting` | 2026-12-02T032521825605 -> 2026-12-02T221409648849 | 17 changed (every tool) | quiet |
| 2026-12-02 | `remote/dev.tanod/tanod` | 2026-12-02T032454807089 -> 2026-12-02T221408131551 | 43 changed | quiet |
| 2026-12-02 | `remote/dev.tanod/docs` | 2026-12-02T032454274836 -> 2026-12-02T221407681463 | 8 changed | quiet |
| 2026-12-02 | `remote/io.github.Dragoonhawx/suppliers-net` | 2026-12-02T032446936944 -> 2026-12-02T221405506676 | 1 changed, 3 added | quiet |
| 2026-12-02 | `remote/com.sourcetier/catalog` | 2026-11-30T145359921848 -> 2026-12-02T221358941216 | 3 changed | quiet |
| 2026-12-02 | `remote/com.idosgames/platform` | 2026-12-01T031717789922 -> 2026-12-02T221354359804 | 3 changed, 2 added | quiet |
| 2026-12-02 | `remote/ru.show-stolicy/tickets` | 2026-12-02T032405563201 -> 2026-12-02T221354522174 | 1 added | quiet |
| 2026-12-02 | `remote/com.signalaf/contribution-exchange` | 2026-12-02T032406383800 -> 2026-12-02T221353386603 | 3 changed, 1 added | quiet |
| 2026-12-02 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-01T031717953836 -> 2026-12-02T221352504537 | 1 changed | quiet |
| 2026-12-02 | `remote/com.seraphixsystems/public-records` | 2026-12-02T032354064306 -> 2026-12-02T221351831339 | 7 changed | quiet |
| 2026-12-02 | `remote/io.github.24seagull-beep/sense2-catalogue` | 2026-12-02T032352189062 -> 2026-12-02T221350954063 | 3 changed | quiet |
| 2026-12-02 | `remote/com.lvl2player/sandbox` | 2026-12-02T032328397782 -> 2026-12-02T221343577326 | 26 changed | quiet |
| 2026-12-02 | `remote/video.refs/refs` | 2026-12-01T031718758938 -> 2026-12-02T221339836491 | 2 changed | quiet |
| 2026-12-02 | `remote/io.github.Nero-Engine/removals-pack` | 2026-12-02T032301783768 -> 2026-12-02T221339191882 | 5 changed | quiet |
| 2026-12-02 | `remote/com.rexceltech/pvault` | 2026-12-02T032239059038 -> 2026-12-02T221334972297 | 1 changed | quiet |
| 2026-12-02 | `remote/pl.finwire/data` | 2026-12-02T032236454045 -> 2026-12-02T221335983618 | 1 changed | quiet |
| 2026-12-02 | `remote/com.professorotter/activities` | 2026-12-02T032229757237 -> 2026-12-02T221333299857 | 23 changed, 2 added | quiet |
| 2026-12-02 | `remote/dev.workers.pomlabs.pom-data-api/youtube-comments-scraper` | 2026-12-02T032215492519 -> 2026-12-02T221330222368 | 1 changed | quiet |
| 2026-12-02 | `remote/dev.workers.pomlabs.pom-data-api/social-video-transcript` | 2026-12-02T032215400244 -> 2026-12-02T221330050786 | 1 changed | quiet |
| 2026-12-02 | `remote/dev.workers.pomlabs.pom-data-api/instagram-comments-scraper` | 2026-12-02T032214973855 -> 2026-12-02T221329602573 | 1 changed | quiet |
| 2026-12-02 | `remote/dev.workers.pomlabs.pom-data-api/image-moderation-tagger` | 2026-12-02T032214905426 -> 2026-12-02T221329455122 | 1 changed | quiet |
| 2026-12-02 | `remote/dev.workers.pomlabs.pom-data-api/google-ads-transparency-scraper` | 2026-12-02T032214867957 -> 2026-12-02T221329188475 | 1 changed | quiet |
| 2026-12-02 | `remote/com.pikasim/pikasim` | 2026-12-02T032202643024 -> 2026-12-02T221328327917 | 1 added | quiet |
| 2026-12-02 | `remote/com.phantompipe/phantom-pipe` | 2026-12-02T032154985134 -> 2026-12-02T221325218804 | 1 added | quiet |
| 2026-12-02 | `remote/com.parcelslash/property-tax-data` | 2026-12-02T032144459342 -> 2026-12-02T221321949033 | 4 changed, 3 added | review |
| 2026-12-02 | `remote/com.paragonelitefight/fight-gear-advisor` | 2026-11-30T145151219098 -> 2026-12-02T221321689787 | 12 changed, 2 added (every tool) | quiet |
| 2026-12-02 | `remote/com.didtheyopen/mcp` | 2026-12-02T032138271105 -> 2026-12-02T221319819288 | 1 changed | quiet |
| 2026-12-02 | `remote/io.outil/outil` | 2026-12-02T032138671443 -> 2026-12-02T221324113200 | 10 changed, 3 added | quiet |
| 2026-12-02 | `remote/com.okfindex/okfindex` | 2026-12-02T032119556198 -> 2026-12-02T221318691943 | 5 changed | quiet |
| 2026-12-02 | `remote/co.civai.nova/mcp-firecrawl` | 2026-12-02T032112839876 -> 2026-12-02T221316484063 | 4 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 106630 substantive, 51106 that changed only numbers (a catalogue counter ticking, a date), 1313 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 87954 | 40473 | 47481 | 0 |
| `a2awire.com` | 4777 | 4777 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 585 | 585 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 388 | 328 | 60 | 0 |
| `sistaminuten.se` | 306 | 8 | 0 | 298 |
| `afbudsrejser.dk` | 305 | 8 | 0 | 297 |
| `akkilahdot.fi` | 305 | 8 | 0 | 297 |
| `restplass.no` | 305 | 8 | 0 | 297 |
| `socialloop.ai` | 295 | 295 | 0 | 0 |
| 12584 other operators | 60513 | 56824 | 3565 | 124 |
