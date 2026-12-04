# MCP server tool changes

Last change observed 2026-12-04T01:37:44+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

162811 changes to a tool definition: 6215 npm releases (5969 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 156596 readings of hosted servers that found their tools changed; 5801 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-04 | `remote/best.opendata.x402/web-intelligence` | 2026-12-03T081609917475 -> 2026-12-04T013745269036 | 211 changed, 8 added, 1 removed (every tool) | review |
| 2026-12-04 | `remote/ai.usedby/usedby` | 2026-12-03T081558574772 -> 2026-12-04T013742779129 | 3 changed, 1 added | quiet |
| 2026-12-04 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-02T221441618087 -> 2026-12-04T013743857161 | 6 changed (every tool) | quiet |
| 2026-12-04 | `remote/se.sistaminuten/travel-search` | 2026-12-03T081544976108 -> 2026-12-04T013741224867 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.andzar22/offstereo` | 2026-12-02T032810692145 -> 2026-12-04T013737859368 | 2 changed | quiet |
| 2026-12-04 | `remote/com.menloinsurance/mcp` | 2026-12-02T032804910445 -> 2026-12-04T013736387427 | 6 changed | quiet |
| 2026-12-04 | `remote/com.herbertandphyllis/mcp` | 2026-12-02T221430852550 -> 2026-12-04T013733965636 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.junoventures/graciebarrajiujitsu-site` | 2026-12-03T081501438538 -> 2026-12-04T013733491826 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.junoventures/filipe-coffee` | 2026-12-03T081454956273 -> 2026-12-04T013733218194 | 3 changed | quiet |
| 2026-12-04 | `remote/com.bakers-math/mcp` | 2026-12-02T032723388773 -> 2026-12-04T013731002260 | 18 changed | quiet |
| 2026-12-04 | `remote/no.apier/mcp` | 2026-12-03T081430863091 -> 2026-12-04T013730473892 | 24 changed (every tool) | quiet |
| 2026-12-04 | `remote/me.aumara/guest` | 2026-12-02T032721561447 -> 2026-12-04T013729905761 | 1 added | quiet |
| 2026-12-04 | `remote/com.ayakligol/villas` | 2026-12-02T032723259973 -> 2026-12-04T013730252647 | 14 changed (every tool) | quiet |
| 2026-12-04 | `remote/com.worldofcine/movie-discovery` | 2026-12-03T081421547038 -> 2026-12-04T013728346355 | 9 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.integrarobot/whyhumanoid` | 2026-12-02T221423093045 -> 2026-12-04T013727633085 | 3 changed | quiet |
| 2026-12-04 | `remote/com.wintraits/wintraits` | 2026-12-02T221423882700 -> 2026-12-04T013727806133 | 21 changed (every tool) | quiet |
| 2026-12-04 | `remote/io.github.dimabalony/whentofly` | 2026-12-02T032655377920 -> 2026-12-04T013728261053 | 1 changed | quiet |
| 2026-12-04 | `remote/ai.whatsupin/events` | 2026-12-02T221421820746 -> 2026-12-04T013726799271 | 1 changed | quiet |
| 2026-12-04 | `remote/com.vynqlo/vynqlo-mcp` | 2026-12-03T081344424896 -> 2026-12-04T013726783352 | 1 changed | quiet |
| 2026-12-04 | `remote/xyz.vigfox/vigfox` | 2026-12-02T221419217277 -> 2026-12-04T013723691451 | 10 changed (every tool) | review |
| 2026-12-04 | `remote/io.github.junoventures/vilamadalena-sampa-br` | 2026-12-03T081332187501 -> 2026-12-04T013724133542 | 3 changed | quiet |
| 2026-12-04 | `remote/io.github.junoventures/vilabuarque-sampa-br` | 2026-12-03T081332586144 -> 2026-12-04T013724060899 | 3 changed | quiet |
| 2026-12-04 | `remote/org.veralabs/coach` | 2026-12-02T032621854730 -> 2026-12-04T013722299978 | 1 changed | quiet |
| 2026-12-04 | `remote/no.verako/verako` | 2026-12-02T032622218043 -> 2026-12-04T013722933590 | 10 changed (every tool) | quiet |
| 2026-12-04 | `remote/com.velquent/velquent-mcp` | 2026-12-02T032620789984 -> 2026-12-04T013722425290 | 1 changed | quiet |
| 2026-12-04 | `remote/xyz.urbangametheory/urban-game-theory` | 2026-12-03T081308732831 -> 2026-12-04T013722593765 | 5 changed | quiet |
| 2026-12-04 | `remote/io.github.JJordPy/uk-business-check` | 2026-12-03T081258823688 -> 2026-12-04T013719846838 | 6 changed, 4 added | quiet |
| 2026-12-04 | `remote/io.github.JJordPy/official-records-hub` | 2026-12-03T081259650787 -> 2026-12-04T013719301844 | 8 changed, 6 added | quiet |
| 2026-12-04 | `remote/dev.workers.fmf-x402.truncated-tool-output-checker/truncated-tool-output-checker` | 2026-12-03T081249641692 -> 2026-12-04T013718896769 | 1 changed | review |
| 2026-12-04 | `remote/io.github.JJordPy/travel-check` | 2026-12-02T032546966788 -> 2026-12-04T013717792607 | 1 changed | quiet |
| 2026-12-04 | `remote/co.truerent/rental-review` | 2026-12-02T032551345301 -> 2026-12-04T013720382687 | 7 changed (every tool) | quiet |
| 2026-12-04 | `remote/com.tickmarkbooks/mcp` | 2026-12-03T081223991125 -> 2026-12-04T013715912412 | 2 changed | quiet |
| 2026-12-04 | `remote/com.thefomite/fomite` | 2026-12-03T081218744806 -> 2026-12-04T013714781432 | 1 changed | quiet |
| 2026-12-04 | `remote/com.thefilmmap/filming-locations` | 2026-12-02T032516479391 -> 2026-12-04T013714421505 | 2 changed | quiet |
| 2026-12-04 | `remote/pl.synapsite/cennik` | 2026-12-02T032450671258 -> 2026-12-04T013710083425 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/tanod` | 2026-12-03T081200189198 -> 2026-12-04T013716107496 | 20 changed | quiet |
| 2026-12-04 | `remote/dev.tanod/docs` | 2026-12-03T081159724480 -> 2026-12-04T013712134051 | 8 changed | quiet |
| 2026-12-04 | `remote/net.swaptitan/swaptitan` | 2026-12-03T081152381329 -> 2026-12-04T013708892999 | 1 changed | quiet |
| 2026-12-04 | `remote/io.github.cryptoconspiracy/vurto-swap` | 2026-12-03T081153032547 -> 2026-12-04T013710170905 | 1 changed | quiet |
| 2026-12-04 | `remote/com.stunlist/stunlist` | 2026-12-03T081144457387 -> 2026-12-04T013707407820 | 12 changed | quiet |
| 2026-12-04 | `remote/work.agentexchange/token-security-check` | 2026-12-02T032437846447 -> 2026-12-04T013705379688 | 1 added | review |
| 2026-12-04 | `remote/work.agentexchange/crypto-address-risk` | 2026-12-02T032437873071 -> 2026-12-04T013705381043 | 1 added | review |
| 2026-12-04 | `remote/dev.workers.fmf-x402.stable-payload-pin/stable-payload-pin` | 2026-12-03T081134081359 -> 2026-12-04T013701584756 | 1 changed | review |
| 2026-12-04 | `remote/com.sourcetier/catalog` | 2026-12-02T221358941216 -> 2026-12-04T013700050520 | 1 changed | quiet |
| 2026-12-04 | `remote/com.idosgames/platform` | 2026-12-02T221354359804 -> 2026-12-04T013657424535 | 35 changed, 2 added | quiet |
| 2026-12-04 | `remote/com.silkvin/agent-door` | 2026-12-03T081104569898 -> 2026-12-04T013656459026 | 3 changed, 1 added | quiet |
| 2026-12-04 | `remote/io.github.GeminiGeorge22/shoe-count` | 2026-12-03T081056494627 -> 2026-12-04T013654637064 | 3 changed (every tool) | review |
| 2026-12-04 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-02T221352504537 -> 2026-12-04T013654380155 | 1 changed | quiet |
| 2026-12-04 | `remote/com.caelaralabs/seo` | 2026-12-03T081042330694 -> 2026-12-04T013653143342 | 2 added | quiet |
| 2026-12-04 | `remote/io.github.24seagull-beep/sense2-catalogue` | 2026-12-03T081042532991 -> 2026-12-04T013718326146 | 1 changed | quiet |
| 2026-12-04 | `remote/io.scrapship/scrapship` | 2026-12-02T032336233900 -> 2026-12-04T013647715556 | 3 changed | quiet |
| 2026-12-04 | `remote/link.rentgpu/gpu-market` | 2026-12-03T080955278626 -> 2026-12-04T013645768984 | 1 changed | quiet |
| 2026-12-04 | `remote/dev.workers.fmf-x402.retry-budget-guard/retry-budget-guard` | 2026-12-03T080957463054 -> 2026-12-04T013644506673 | 1 changed | review |
| 2026-12-04 | `remote/video.refs/refs` | 2026-12-02T221339836491 -> 2026-12-04T013644735380 | 1 changed | quiet |
| 2026-12-04 | `remote/ltd.qianyuan/qy-evolution` | 2026-12-03T080928141671 -> 2026-12-04T013642905837 | 1 changed | quiet |
| 2026-12-04 | `remote/pl.finwire/data` | 2026-12-02T221335983618 -> 2026-12-04T013640510554 | 2 changed, 1 added | quiet |
| 2026-12-04 | `remote/com.profullstack/profullstack` | 2026-12-03T080913380945 -> 2026-12-04T013638809135 | 157 changed (every tool) | review |
| 2026-12-04 | `remote/com.professorotter/activities` | 2026-12-03T080912935963 -> 2026-12-04T013638590746 | 6 changed, 1 added | quiet |
| 2026-12-04 | `remote/social.poolster/poolster` | 2026-12-03T080856143467 -> 2026-12-04T013637850598 | 8 changed | quiet |
| 2026-12-04 | `remote/com.postthisdeal/handpicked-deals` | 2026-12-02T032222219328 -> 2026-12-04T013639131236 | 2 added | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 110174 substantive, 51314 that changed only numbers (a catalogue counter ticking, a date), 1323 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 89821 | 42340 | 47481 | 0 |
| `a2awire.com` | 4975 | 4975 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 588 | 588 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `revmesh2074.workers.dev` | 388 | 328 | 60 | 0 |
| `sistaminuten.se` | 308 | 8 | 0 | 300 |
| `afbudsrejser.dk` | 307 | 8 | 0 | 299 |
| `akkilahdot.fi` | 307 | 8 | 0 | 299 |
| `restplass.no` | 307 | 8 | 0 | 299 |
| `socialloop.ai` | 297 | 297 | 0 | 0 |
| 12876 other operators | 62197 | 58298 | 3773 | 126 |
