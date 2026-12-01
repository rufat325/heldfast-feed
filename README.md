# MCP server tool changes

Last change observed 2026-12-01T03:17:30+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 19892 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 47942 hosted endpoints (read daily, and every four hours while they keep changing).

155145 changes to a tool definition: 5988 npm releases (5742 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 149157 readings of hosted servers that found their tools changed; 5455 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-01 | `remote/com.yazilimkocu/yapayzeka` | 2026-11-30T145733039977 -> 2026-12-01T031732105156 | 1 changed | quiet |
| 2026-12-01 | `remote/com.yazilimkocu/belediye` | 2026-11-30T145732868651 -> 2026-12-01T031732202063 | 1 changed | quiet |
| 2026-12-01 | `remote/io.taifoon/coordination-layer.1` | 2026-11-30T145721364479 -> 2026-12-01T031731343041 | 1 changed | quiet |
| 2026-12-01 | `remote/io.suverse.www/catalog` | 2026-11-29T130547736524 -> 2026-12-01T031731197529 | 1 changed | quiet |
| 2026-12-01 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-11-29T160648452952 -> 2026-12-01T031732051659 | 6 changed (every tool) | quiet |
| 2026-12-01 | `remote/se.sistaminuten/travel-search` | 2026-11-30T145715275503 -> 2026-12-01T031729927174 | 1 changed | quiet |
| 2026-12-01 | `remote/com.entangleeq/pay-transparency` | 2026-11-30T145637296584 -> 2026-12-01T031730469154 | 2 changed | quiet |
| 2026-12-01 | `remote/org.omenz.www/agent-tools` | 2026-11-30T145659910291 -> 2026-12-01T031728513980 | 1 added | quiet |
| 2026-12-01 | `remote/coach.marian/mentoring-inquiry-builder` | 2026-11-30T145654052238 -> 2026-12-01T031729098741 | 10 changed (every tool) | quiet |
| 2026-12-01 | `remote/io.github.TMcodingarc/bull-otc` | 2026-11-30T145627402635 -> 2026-12-01T031726219225 | 15 changed, 1 added | quiet |
| 2026-12-01 | `remote/com.anchorterminal/anchor-terminal` | 2026-11-29T135133307699 -> 2026-12-01T031724573687 | 1 changed | quiet |
| 2026-12-01 | `remote/com.wintraits/wintraits` | 2026-11-30T145605962639 -> 2026-12-01T031724312203 | 1 changed | quiet |
| 2026-12-01 | `remote/com.thefomite/fomite` | 2026-11-30T090717573363 -> 2026-12-01T031720627554 | 1 changed | quiet |
| 2026-12-01 | `remote/io.github.cryptoconspiracy/vurto-swap` | 2026-11-29T130238315614 -> 2026-12-01T031719772484 | 1 changed | quiet |
| 2026-12-01 | `remote/com.idosgames/platform` | 2026-11-29T225803542202 -> 2026-12-01T031717789922 | 1 changed | quiet |
| 2026-12-01 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-11-30T145338336525 -> 2026-12-01T031717953836 | 1 changed | quiet |
| 2026-12-01 | `remote/video.refs/refs` | 2026-11-30T145249768330 -> 2026-12-01T031718758938 | 1 changed | quiet |
| 2026-12-01 | `remote/com.postalref/postalref` | 2026-11-30T145218175857 -> 2026-12-01T031713025784 | 1 changed | quiet |
| 2026-12-01 | `remote/ai.priorlight/priorlight` | 2026-11-30T090645130397 -> 2026-12-01T031731001995 | 2 changed | quiet |
| 2026-12-01 | `remote/com.partstable/mcp` | 2026-11-30T090634318765 -> 2026-12-01T031709781345 | 1 changed | quiet |
| 2026-12-01 | `remote/com.paidhandshake/exchange` | 2026-11-29T225754839804 -> 2026-12-01T031707724617 | 1 changed, 1 added | quiet |
| 2026-12-01 | `remote/io.outil/outil` | 2026-11-30T145148474166 -> 2026-12-01T031710648009 | 7 changed, 6 added | quiet |
| 2026-12-01 | `remote/co.civai.nova/mcp-firecrawl` | 2026-11-30T145128256900 -> 2026-12-01T031707775652 | 1 changed | quiet |
| 2026-12-01 | `remote/tech.tresbien/drupal-code-query` | 2026-11-29T225748329474 -> 2026-12-01T031703105516 | 6 changed | quiet |
| 2026-12-01 | `remote/de.viafrei/mcp` | 2026-11-30T145018802540 -> 2026-12-01T031704365625 | 2 changed | quiet |
| 2026-12-01 | `remote/io.github.greatscottatl/x402-cluster` | 2026-11-30T150630308162 -> 2026-12-01T031658227070 | 1 changed | review |
| 2026-12-01 | `remote/com.yazilimkocu/erp` | 2026-11-30T150627941687 -> 2026-12-01T031658082392 | 1 changed | quiet |
| 2026-12-01 | `remote/com.yazilimkocu/crm` | 2026-11-30T150627616425 -> 2026-12-01T031657822985 | 1 changed | quiet |
| 2026-12-01 | `remote/studio.gradients/mcp` | 2026-11-30T150431618012 -> 2026-12-01T031655714886 | 1 changed | quiet |
| 2026-12-01 | `remote/io.github.firecrawl/firecrawl-mcp-server` | 2026-11-30T144802063280 -> 2026-12-01T031655518911 | 1 changed | quiet |
| 2026-12-01 | `remote/io.github.EasyGerber/easygerber` | 2026-11-30T090504411672 -> 2026-12-01T031654824058 | 5 changed | quiet |
| 2026-12-01 | `remote/fi.akkilahdot/travel-search` | 2026-11-30T150343516069 -> 2026-12-01T031654817223 | 1 changed | quiet |
| 2026-12-01 | `remote/app.workfinds/jobs` | 2026-11-30T150334454236 -> 2026-12-01T031654078129 | 1 changed | quiet |
| 2026-12-01 | `remote/io.github.sudzikcoin/versum-agent-assistant` | 2026-11-29T130100797668 -> 2026-12-01T031654944753 | 1 changed | quiet |
| 2026-12-01 | `remote/io.github.iyuyoung/wordsearchclub` | 2026-11-30T090503505175 -> 2026-12-01T031653747879 | 1 changed | quiet |
| 2026-12-01 | `remote/dev.vetagent/vetagent` | 2026-11-30T090502924107 -> 2026-12-01T031653609107 | 2 changed | quiet |
| 2026-12-01 | `remote/tech.upto/up-to-tech` | 2026-11-29T160615147772 -> 2026-12-01T031652222730 | 5 changed, 2 added | quiet |
| 2026-12-01 | `remote/gg.unicum/wot-stats` | 2026-11-30T150229923085 -> 2026-12-01T031652615032 | 2 changed | quiet |
| 2026-12-01 | `remote/mx.techstore/catalog` | 2026-11-30T150125111475 -> 2026-12-01T031652238275 | 1 added | quiet |
| 2026-12-01 | `remote/io.theagentindex/agent-index` | 2026-11-29T130005941773 -> 2026-12-01T031649418245 | 1 changed | quiet |
| 2026-12-01 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-11-30T150137163948 -> 2026-12-01T031649685355 | 1 changed | quiet |
| 2026-12-01 | `remote/work.agentexchange/transaction-explain` | 2026-11-30T090459077624 -> 2026-12-01T031646477092 | 1 removed | quiet |
| 2026-12-01 | `remote/work.agentexchange/token-supply` | 2026-11-30T090458853894 -> 2026-12-01T031647242293 | 1 removed | quiet |
| 2026-12-01 | `remote/work.agentexchange/native-balance` | 2026-11-30T090458451663 -> 2026-12-01T031645778816 | 1 removed | quiet |
| 2026-12-01 | `remote/work.agentexchange/chain-gas-price` | 2026-11-30T090458332102 -> 2026-12-01T031645698086 | 1 removed | quiet |
| 2026-12-01 | `remote/io.github.techbybuild/stofscout-mcp` | 2026-11-29T125936733554 -> 2026-12-01T031646831310 | 6 changed, 1 added (every tool) | quiet |
| 2026-12-01 | `remote/io.github.eamwhite1/xrpl-referee` | 2026-11-29T125542019317 -> 2026-12-01T031649196608 | 1 changed | quiet |
| 2026-12-01 | `remote/com.achivx/stablescan` | 2026-11-30T150039605188 -> 2026-12-01T031646176374 | 2 changed | quiet |
| 2026-12-01 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-11-30T150022478106 -> 2026-12-01T031643702242 | 8 changed, 33 added, 3 removed | quiet |
| 2026-12-01 | `remote/io.github.benzatkulak-collab/socialperks` | 2026-11-29T225732515351 -> 2026-12-01T031643817311 | 1 changed | quiet |
| 2026-12-01 | `remote/dev.socialtap/mcp` | 2026-11-30T150024107217 -> 2026-12-01T031644337005 | 1 changed | quiet |
| 2026-12-01 | `remote/ai.shorti/shorti` | 2026-11-29T014330212522 -> 2026-12-01T031642856198 | 3 changed | quiet |
| 2026-12-01 | `remote/fr.scorelook/capucine` | 2026-11-30T145904835105 -> 2026-12-01T031641546328 | 8 changed, 2 added, 24 removed (every tool) | quiet |
| 2026-12-01 | `remote/com.seeksat/seeksat` | 2026-11-30T090454965013 -> 2026-12-01T031640975843 | 3 changed | quiet |
| 2026-12-01 | `remote/co.sailrides/sail` | 2026-11-29T135147770860 -> 2026-12-01T031641309910 | 2 changed | quiet |
| 2026-12-01 | `remote/io.github.ronrey/comos-federation` | 2026-11-29T225737903163 -> 2026-12-01T031644011641 | 3 changed | quiet |
| 2026-12-01 | `remote/app.rarylib/rarylib` | 2026-11-29T225729089127 -> 2026-12-01T031639046671 | 21 changed, 1 removed (every tool) | quiet |
| 2026-12-01 | `remote/gg.pixly/mcp` | 2026-11-29T135144232423 -> 2026-12-01T031642501631 | 2 changed | quiet |
| 2026-12-01 | `remote/ai.codegene/codegene` | 2026-11-30T090541022446 -> 2026-12-01T031641524327 | 4 changed, 7 added | quiet |
| 2026-12-01 | `remote/me.onlinetherapy/online-therapy` | 2026-11-30T145602396345 -> 2026-12-01T031636259155 | 1 changed, 1 added | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 102846 substantive, 50996 that changed only numbers (a catalogue counter ticking, a date), 1303 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 86087 | 38606 | 47481 | 0 |
| `a2awire.com` | 4643 | 4643 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 583 | 583 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `civai.co` | 405 | 405 | 0 | 0 |
| `revmesh2074.workers.dev` | 388 | 328 | 60 | 0 |
| `sistaminuten.se` | 304 | 8 | 0 | 296 |
| `afbudsrejser.dk` | 303 | 8 | 0 | 295 |
| `akkilahdot.fi` | 303 | 8 | 0 | 295 |
| `restplass.no` | 303 | 8 | 0 | 295 |
| `socialloop.ai` | 293 | 293 | 0 | 0 |
| 12257 other operators | 58624 | 55047 | 3455 | 122 |
