# MCP server tool changes

Last change observed 2026-12-14T21:45:06+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 20942 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 53088 hosted endpoints (read daily, and every four hours while they keep changing).

168774 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162437 readings of hosted servers that found their tools changed; 6031 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-14 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-14T040257238495 -> 2026-12-14T214513418678 | 6 changed (every tool) | quiet |
| 2026-12-14 | `remote/io.github.Rupesh7128/cofounderbase` | 2026-12-14T040246517251 -> 2026-12-14T214507870315 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.dimabalony/whentofly` | 2026-12-13T085653644368 -> 2026-12-14T214501643751 | 1 changed | quiet |
| 2026-12-14 | `remote/ai.whatsupin/events` | 2026-12-14T040228423870 -> 2026-12-14T214501168117 | 7 changed | quiet |
| 2026-12-14 | `remote/com.idosgames/platform` | 2026-12-14T040223229865 -> 2026-12-14T214546594095 | 3 changed, 4 added, 7 removed | quiet |
| 2026-12-14 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-13T085626457015 -> 2026-12-14T214449779190 | 1 changed, 2 added | quiet |
| 2026-12-14 | `remote/com.phantompipe/phantom-pipe` | 2026-12-14T040206648179 -> 2026-12-14T214439495195 | 2 changed | quiet |
| 2026-12-14 | `remote/studio.gradients/mcp` | 2026-12-14T040209711167 -> 2026-12-14T214420747285 | 1 changed | quiet |
| 2026-12-14 | `remote/io.kompare/search` | 2026-12-14T040150404492 -> 2026-12-14T214421870059 | 4 changed (every tool) | quiet |
| 2026-12-14 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-14T040139669364 -> 2026-12-14T214414999835 | 1 changed | quiet |
| 2026-12-14 | `remote/dev.kitscout/kitscout` | 2026-12-13T085557678523 -> 2026-12-14T214416236236 | 1 changed | quiet |
| 2026-12-14 | `remote/com.easykmarket.vote/votebox-law` | 2026-12-14T040149273876 -> 2026-12-14T214420260162 | 3 changed | quiet |
| 2026-12-14 | `remote/com.croisa/mcp` | 2026-12-13T085608149535 -> 2026-12-14T214418133866 | 2 changed | quiet |
| 2026-12-14 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-14T040142848758 -> 2026-12-14T214414490615 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.grzesir/botspot-trading` | 2026-12-13T085555916752 -> 2026-12-14T214415283212 | 8 changed | review |
| 2026-12-14 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-14T040136140336 -> 2026-12-14T214412223712 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.QDThead/signal-lab` | 2026-12-12T015742399810 -> 2026-12-14T214406808778 | 2 changed, 2 added | quiet |
| 2026-12-14 | `remote/com.imagiolabs.relay/imagio-relay` | 2026-12-14T040135835346 -> 2026-12-14T214405206199 | 6 changed | review |
| 2026-12-14 | `remote/com.radar-cnpj/radar-cnpj` | 2026-12-13T085553524722 -> 2026-12-14T214404921587 | 2 changed | quiet |
| 2026-12-14 | `remote/pl.kiedysport/sport` | 2026-12-13T085548933386 -> 2026-12-14T214407587103 | 1 changed | quiet |
| 2026-12-14 | `remote/com.shipshapedata/shipshape-data` | 2026-12-12T201148357095 -> 2026-12-14T214358218033 | 1 changed | quiet |
| 2026-12-14 | `remote/ai.vizoo/vizooai` | 2026-12-14T040129984805 -> 2026-12-14T214406342019 | 11 changed | quiet |
| 2026-12-14 | `remote/tax.terminal/filing` | 2026-12-14T040124994724 -> 2026-12-14T214355832263 | 1 changed | quiet |
| 2026-12-14 | `remote/me.freetoolsfan/free-tool-directory` | 2026-12-14T040125308893 -> 2026-12-14T214401228175 | 3 added | quiet |
| 2026-12-14 | `remote/com.obriym-crm/mcp` | 2026-12-14T040130353510 -> 2026-12-14T214359561572 | 3 changed, 4 added | quiet |
| 2026-12-14 | `remote/com.multicinesortega/cartelera` | 2026-12-14T040130180472 -> 2026-12-14T214359098579 | 1 changed | quiet |
| 2026-12-14 | `remote/com.dcblueprint/data-centres` | 2026-12-14T040123812446 -> 2026-12-14T214355676214 | 2 changed | quiet |
| 2026-12-14 | `remote/com.cooperemail/cooper-email` | 2026-12-14T040122925399 -> 2026-12-14T214354676993 | 1 changed | quiet |
| 2026-12-14 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-13T085545450484 -> 2026-12-14T214357677975 | 1 added | quiet |
| 2026-12-14 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-12T201156088652 -> 2026-12-14T214358246759 | 2 changed | quiet |
| 2026-12-14 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-14T040127039284 -> 2026-12-14T214352958870 | 74 changed | quiet |
| 2026-12-14 | `remote/com.toiseai/toise` | 2026-12-12T201145332701 -> 2026-12-14T214354684995 | 6 changed | quiet |
| 2026-12-14 | `remote/com.ortexo/mcp` | 2026-12-12T201144156375 -> 2026-12-14T214352155541 | 2 changed | quiet |
| 2026-12-14 | `remote/com.enhancedint/enhanced-intelligence` | 2026-12-13T085529298246 -> 2026-12-14T214351553150 | 2 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.9` | 2026-12-14T040120286124 -> 2026-12-14T214348462935 | 1 changed, 1 added | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.2` | 2026-12-14T040120583118 -> 2026-12-14T214348068089 | 15 changed, 11 added | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso-social-media-manager` | 2026-12-14T040120963907 -> 2026-12-14T214348528969 | 9 changed, 1 added | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso-ai-ad-generator` | 2026-12-14T040120468662 -> 2026-12-14T214348698766 | 2 changed, 1 added | quiet |
| 2026-12-14 | `remote/fr.ip73/ip73` | 2026-12-14T040126481237 -> 2026-12-14T214349409484 | 2 changed | quiet |
| 2026-12-14 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-14T040124659041 -> 2026-12-14T214348710844 | 1 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-14T040122866048 -> 2026-12-14T214347838526 | 1 changed, 1 added | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.5` | 2026-12-14T040122106521 -> 2026-12-14T214347303101 | 2 changed, 1 added | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.15` | 2026-12-14T040121576275 -> 2026-12-14T214347214331 | 3 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-14T040122532581 -> 2026-12-14T214347235004 | 4 changed | quiet |
| 2026-12-14 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-14T040125374197 -> 2026-12-14T214348535561 | 4 changed, 11 added | quiet |
| 2026-12-14 | `remote/io.github.evolutionlabs-dev/signal-bureau` | 2026-12-12T015701634673 -> 2026-12-14T214354459126 | 2 changed | quiet |
| 2026-12-14 | `remote/io.github.Nutshell2000/agent-data-tools-all` | 2026-12-14T040117027065 -> 2026-12-14T214350993732 | 2 changed | quiet |
| 2026-12-14 | `remote/com.usehyperodds/mcp` | 2026-12-12T201140404771 -> 2026-12-14T214347819551 | 1 changed | review |
| 2026-12-14 | `remote/com.enhancedint/shesmydoglady` | 2026-12-13T085543321642 -> 2026-12-14T214349231931 | 2 changed | quiet |
| 2026-12-14 | `remote/uk.firstmention.api/automaton` | 2026-12-14T040121392977 -> 2026-12-14T214346826289 | 20 changed, 2 added | quiet |
| 2026-12-14 | `remote/io.github.whiteknightonhorse/apibase` | 2026-12-14T040122210094 -> 2026-12-14T214346606147 | 11 added | quiet |
| 2026-12-14 | `remote/io.github.beneb89/changegamer` | 2026-12-12T201150692944 -> 2026-12-14T214349248230 | 1 changed | quiet |
| 2026-12-14 | `remote/com.enhancedint/es-luxury` | 2026-12-13T085539293282 -> 2026-12-14T214352024401 | 2 changed | quiet |
| 2026-12-14 | `remote/com.a2a2p/a2a2p` | 2026-12-14T040120911604 -> 2026-12-14T214346178114 | 2 changed | quiet |
| 2026-12-14 | `remote/app.eezly/nana` | 2026-12-14T040120538374 -> 2026-12-14T214345926831 | 10 changed | quiet |
| 2026-12-14 | `remote/com.vidreno/mcp` | 2026-12-12T015723065949 -> 2026-12-14T214346490356 | 2 changed | quiet |
| 2026-12-14 | `remote/com.trendtemplate/templates` | 2026-12-13T085544649567 -> 2026-12-14T214344605217 | 2 changed | quiet |
| 2026-12-14 | `remote/com.trackerhacker/mcp` | 2026-12-14T040137152564 -> 2026-12-14T214342894065 | 7 changed | quiet |
| 2026-12-14 | `remote/app.seatsherpa/rides` | 2026-12-13T085543833153 -> 2026-12-14T214342805702 | 5 changed | quiet |
| 2026-12-14 | `remote/com.radarbg/radar-tools` | 2026-12-14T040137215520 -> 2026-12-14T214346612433 | 21 changed, 92 added | review |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113759 substantive, 53680 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `hermoso.ai` | 463 | 462 | 1 | 0 |
| `revmesh2074.workers.dev` | 417 | 353 | 64 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 318 | 318 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 66061 | 61353 | 4274 | 434 |
