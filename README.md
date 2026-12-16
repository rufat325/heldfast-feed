# MCP server tool changes

Last change observed 2026-12-16T09:23:49+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 22054 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 58965 hosted endpoints (read daily, and every four hours while they keep changing).

168940 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162603 readings of hosted servers that found their tools changed; 6036 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-16 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-15T195350407268 -> 2026-12-16T092355449801 | 6 changed (every tool) | quiet |
| 2026-12-16 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-14T214507870315 -> 2026-12-16T092354609062 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.dimabalony/whentofly` | 2026-12-15T195350424993 -> 2026-12-16T092355223259 | 1 changed | quiet |
| 2026-12-16 | `remote/ai.whatsupin/events` | 2026-12-15T195347972242 -> 2026-12-16T092348409672 | 1 changed | quiet |
| 2026-12-16 | `remote/com.thefomite/fomite` | 2026-12-15T195344294308 -> 2026-12-16T092343496217 | 1 changed | quiet |
| 2026-12-16 | `remote/com.idosgames/platform` | 2026-12-14T214546594095 -> 2026-12-16T092348646443 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-15T195341314505 -> 2026-12-16T092336600149 | 1 changed | quiet |
| 2026-12-16 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-15T195342902392 -> 2026-12-16T092337093387 | 1 changed | quiet |
| 2026-12-16 | `remote/com.phantompipe/phantom-pipe` | 2026-12-14T214439495195 -> 2026-12-16T092336734894 | 1 changed | quiet |
| 2026-12-16 | `remote/com.partstable/mcp` | 2026-12-15T195335961207 -> 2026-12-16T092330565614 | 1 changed | quiet |
| 2026-12-16 | `remote/io.l3r/mcp` | 2026-12-15T195330225433 -> 2026-12-16T092325203274 | 49 changed (every tool) | quiet |
| 2026-12-16 | `remote/io.kompare/search` | 2026-12-15T195329349776 -> 2026-12-16T092319683080 | 1 changed | quiet |
| 2026-12-16 | `remote/dev.kitscout/kitscout` | 2026-12-15T195326830182 -> 2026-12-16T092312318900 | 1 changed | quiet |
| 2026-12-16 | `remote/com.jojapi/sms-verify` | 2026-12-15T195324635430 -> 2026-12-16T092306770677 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.grzesir/botspot-trading` | 2026-12-15T195322504383 -> 2026-12-16T092306446297 | 6 changed | quiet |
| 2026-12-16 | `remote/com.patchmcp/patch` | 2026-12-15T195337212998 -> 2026-12-16T092259358345 | 4 changed | quiet |
| 2026-12-16 | `remote/io.github.Damien829/aipaygen` | 2026-12-15T195323663130 -> 2026-12-16T092300535505 | 1 changed, 1 added | quiet |
| 2026-12-16 | `remote/xyz.octio/octio` | 2026-12-15T195337648652 -> 2026-12-16T092257753669 | 3 changed | review |
| 2026-12-16 | `remote/studio.gradients/mcp` | 2026-12-15T195337916152 -> 2026-12-16T092255364017 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-15T195355038107 -> 2026-12-16T092252991378 | 2 changed | quiet |
| 2026-12-16 | `remote/com.shipshapedata/shipshape-data` | 2026-12-14T214358218033 -> 2026-12-16T092252512814 | 1 changed | quiet |
| 2026-12-16 | `remote/tax.terminal/filing` | 2026-12-15T195353221386 -> 2026-12-16T092251249250 | 1 changed | quiet |
| 2026-12-16 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-15T195353604418 -> 2026-12-16T092252526045 | 1 changed | quiet |
| 2026-12-16 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-14T214401228175 -> 2026-12-16T092252439292 | 1 added | quiet |
| 2026-12-16 | `remote/com.vidreno/mcp` | 2026-12-15T195321822750 -> 2026-12-16T092254664028 | 4 changed | quiet |
| 2026-12-16 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-15T195320977682 -> 2026-12-16T092254269420 | 1 added | quiet |
| 2026-12-16 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-15T195321311517 -> 2026-12-16T092254536212 | 2 changed | quiet |
| 2026-12-16 | `remote/com.enhancedint/enhanced-intelligence` | 2026-12-15T195350924161 -> 2026-12-16T092249994742 | 2 changed | quiet |
| 2026-12-16 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-14T214420260162 -> 2026-12-16T092253544222 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.hermoso-ai/hermoso.9` | 2026-12-15T195348199081 -> 2026-12-16T092248218253 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.hermoso-ai/hermoso.2` | 2026-12-15T195348747238 -> 2026-12-16T092248949515 | 10 changed | quiet |
| 2026-12-16 | `remote/io.github.hermoso-ai/hermoso-social-media-manager` | 2026-12-15T195348495583 -> 2026-12-16T092248367485 | 10 changed | quiet |
| 2026-12-16 | `remote/io.github.beneb89/changegamer` | 2026-12-14T214349248230 -> 2026-12-16T092248859349 | 1 changed | quiet |
| 2026-12-16 | `remote/com.usehyperodds/mcp` | 2026-12-14T214347819551 -> 2026-12-16T092248281037 | 2 changed | quiet |
| 2026-12-16 | `remote/com.trendtemplate/templates` | 2026-12-15T195319069666 -> 2026-12-16T092249823598 | 2 changed | quiet |
| 2026-12-16 | `remote/com.trackerhacker/mcp` | 2026-12-15T195318681625 -> 2026-12-16T092250816696 | 1 added | quiet |
| 2026-12-16 | `remote/com.holidayready/travel-insurance-quotes` | 2026-12-15T195349094164 -> 2026-12-16T092248304260 | 1 changed | quiet |
| 2026-12-16 | `remote/ru.arckep/mcp` | 2026-12-15T195323820201 -> 2026-12-16T092254540195 | 5 changed | quiet |
| 2026-12-16 | `remote/io.github.richardsolomou/praetorium` | 2026-12-15T195317849115 -> 2026-12-16T092250906565 | 1 changed, 1 added | quiet |
| 2026-12-16 | `remote/io.github.hermoso-ai/hermoso.7` | 2026-12-15T195319374503 -> 2026-12-16T092248518452 | 10 changed | quiet |
| 2026-12-16 | `remote/io.github.hermoso-ai/hermoso.1` | 2026-12-15T195319505662 -> 2026-12-16T092248266920 | 10 changed | quiet |
| 2026-12-16 | `remote/com.radarbg/radar-tools` | 2026-12-15T195319583991 -> 2026-12-16T092254848531 | 27 changed, 1 removed | quiet |
| 2026-12-16 | `remote/com.enhancedint/es-luxury` | 2026-12-15T195323633323 -> 2026-12-16T092251326874 | 2 changed | quiet |
| 2026-12-16 | `remote/app.seatsherpa/rides` | 2026-12-15T195315388273 -> 2026-12-16T092250634812 | 5 changed | quiet |
| 2026-12-16 | `remote/org.polyform/polyform` | 2026-12-15T195321442735 -> 2026-12-16T092247001329 | 34 added | quiet |
| 2026-12-16 | `remote/org.georgiacommons/georgia-commons` | 2026-12-15T195311376835 -> 2026-12-16T092246655941 | 1 changed | quiet |
| 2026-12-16 | `remote/net.pendingdelete/mcp` | 2026-12-15T195312438497 -> 2026-12-16T092245996731 | 1 changed | quiet |
| 2026-12-16 | `remote/jp.cloneai.ai/agent-hub` | 2026-12-15T195320062141 -> 2026-12-16T092248515702 | 2 changed | quiet |
| 2026-12-16 | `remote/io.sslip.2-29-135-242/radar-agent-tools` | 2026-12-15T195320847170 -> 2026-12-16T092251305354 | 27 changed, 1 removed | quiet |
| 2026-12-16 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-15T195336061008 -> 2026-12-16T092249972574 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.bluetouff/polradar` | 2026-12-14T040133116255 -> 2026-12-16T092248694214 | 3 changed | quiet |
| 2026-12-16 | `remote/com.x402toolshop/tools` | 2026-12-15T195318225359 -> 2026-12-16T092246273085 | 1 changed | quiet |
| 2026-12-16 | `remote/com.padawanconsulting/agentstall` | 2026-12-15T195318448060 -> 2026-12-16T092247297326 | 1 added | quiet |
| 2026-12-16 | `remote/com.doseedo/doseedo` | 2026-12-15T195317735715 -> 2026-12-16T092245834674 | 1 changed | quiet |
| 2026-12-16 | `remote/io.github.Capital-W-Holdings/us-property-parcel-real-estate-debt.2` | 2026-12-15T195310775238 -> 2026-12-16T092245060505 | 1 changed | quiet |
| 2026-12-16 | `remote/co.deadbrands/arena` | 2026-12-15T195311546398 -> 2026-12-16T092255032667 | 30 changed, 7 added | quiet |
| 2026-12-16 | `remote/app.launchfiles/launchfiles` | 2026-12-15T195310806332 -> 2026-12-16T092245099293 | 3 added | quiet |
| 2026-12-16 | `remote/com.brofindai/brofindai` | 2026-12-14T214337800364 -> 2026-12-16T092243908365 | 1 changed | quiet |
| 2026-12-16 | `remote/kr.xdata/xboss-mcp` | 2026-12-14T214341133863 -> 2026-12-16T092246307065 | 8 added | quiet |
| 2026-12-16 | `remote/io.github.hermoso-ai/hermoso.3` | 2026-12-15T195309430710 -> 2026-12-16T092243287844 | 3 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113871 substantive, 53734 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `hermoso.ai` | 487 | 486 | 1 | 0 |
| `revmesh2074.workers.dev` | 417 | 353 | 64 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 320 | 320 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 66201 | 61439 | 4328 | 434 |
