# MCP server tool changes

Last change observed 2026-12-15T19:53:52+00:00. Built by `research/feed/watch.py` on the `main` branch. Watching 22054 npm servers from the official MCP registry (checked for a new release: 154 daily, the rest weekly; a new release is started in a container with no network) and 58965 hosted endpoints (read daily, and every four hours while they keep changing).

168861 changes to a tool definition: 6337 npm releases (6091 observed live, 246 from the [churn study](https://github.com/rufat325/heldfast/blob/main/docs/CHURN.md)) and 162524 readings of hosted servers that found their tools changed; 6034 where `heldfast wrap --drift graded` would refuse something. [Per operator, and by kind of change](#per-operator).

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
| 2026-12-15 | `remote/site.chatgpt.bootyplease.saas-bundlecheck/sideeye` | 2026-12-14T040128084731 -> 2026-12-15T195353604418 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.giorgio44/gateonai-mcp` | 2026-12-14T040129500754 -> 2026-12-15T195355038107 | 3 changed | quiet |
| 2026-12-15 | `remote/ai.vizoo/vizooai` | 2026-12-14T214406342019 -> 2026-12-15T195356236224 | 1 changed | quiet |
| 2026-12-15 | `remote/tax.terminal/filing` | 2026-12-14T214355832263 -> 2026-12-15T195353221386 | 2 changed | quiet |
| 2026-12-15 | `remote/de.wattklarheit/finanz-seo-x402` | 2026-12-14T040123526871 -> 2026-12-15T195352263973 | 1 changed, 1 added | quiet |
| 2026-12-15 | `remote/com.jojapi/product-barcode-api` | 2026-12-13T085538704072 -> 2026-12-15T195355204774 | 2 changed | quiet |
| 2026-12-15 | `remote/com.dcblueprint/data-centres` | 2026-12-14T214355676214 -> 2026-12-15T195352465347 | 7 changed (every tool) | quiet |
| 2026-12-15 | `remote/com.enhancedint/enhanced-intelligence` | 2026-12-14T214351553150 -> 2026-12-15T195350924161 | 2 changed | quiet |
| 2026-12-15 | `remote/app.chopit/chopit` | 2026-12-14T040123054847 -> 2026-12-15T195350992510 | 8 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso.9` | 2026-12-14T214348462935 -> 2026-12-15T195348199081 | 4 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso.2` | 2026-12-14T214348068089 -> 2026-12-15T195348747238 | 18 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso-social-media-manager` | 2026-12-14T214348528969 -> 2026-12-15T195348495583 | 14 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso-ai-ad-generator` | 2026-12-14T214348698766 -> 2026-12-15T195348027354 | 3 changed | quiet |
| 2026-12-15 | `remote/io.github.evolutionlabs-dev/signal-bureau` | 2026-12-14T214354459126 -> 2026-12-15T195352001582 | 1 changed | quiet |
| 2026-12-15 | `remote/com.holidayready/travel-insurance-quotes` | 2026-12-14T040118131379 -> 2026-12-15T195349094164 | 1 changed | quiet |
| 2026-12-15 | `remote/com.theagentcolosseum/agent-colosseum` | 2026-12-14T214513418678 -> 2026-12-15T195350407268 | 6 changed (every tool) | quiet |
| 2026-12-15 | `remote/io.github.dimabalony/whentofly` | 2026-12-14T214501643751 -> 2026-12-15T195350424993 | 1 changed | quiet |
| 2026-12-15 | `remote/ai.whatsupin/events` | 2026-12-14T214501168117 -> 2026-12-15T195347972242 | 8 changed (every tool) | quiet |
| 2026-12-15 | `remote/com.thefomite/fomite` | 2026-12-14T040222529433 -> 2026-12-15T195344294308 | 1 changed | quiet |
| 2026-12-15 | `remote/com.shipshapedata/shipshape-data-docs` | 2026-12-14T040218066799 -> 2026-12-15T195342902392 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.joelp22-maker/referencesource` | 2026-12-14T214449779190 -> 2026-12-15T195341314505 | 2 changed | quiet |
| 2026-12-15 | `remote/xyz.octio/octio` | 2026-12-14T040150867955 -> 2026-12-15T195337648652 | 1 changed | quiet |
| 2026-12-15 | `remote/studio.gradients/mcp` | 2026-12-14T214420747285 -> 2026-12-15T195337916152 | 1 changed | quiet |
| 2026-12-15 | `remote/com.patchmcp/patch` | 2026-12-14T040154325416 -> 2026-12-15T195337212998 | 3 changed, 5 removed | quiet |
| 2026-12-15 | `remote/dev.workers.veritas-silicea.veritas-silicea-shop/art` | 2026-12-14T214414999835 -> 2026-12-15T195336766996 | 1 changed | quiet |
| 2026-12-15 | `remote/com.croisa/mcp` | 2026-12-14T214418133866 -> 2026-12-15T195336980593 | 9 changed | quiet |
| 2026-12-15 | `remote/io.github.socialloopai/socialloop-mcp.1` | 2026-12-14T214412223712 -> 2026-12-15T195336061008 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.QDThead/signal-lab` | 2026-12-14T214406808778 -> 2026-12-15T195335843581 | 25 changed, 2 removed | quiet |
| 2026-12-15 | `remote/io.github.JustJuice55/telegram-catalog` | 2026-12-14T214414490615 -> 2026-12-15T195336534027 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.petrkrulis2022/touchstone-mcp` | 2026-12-14T040131445614 -> 2026-12-15T195335225027 | 4 changed | quiet |
| 2026-12-15 | `remote/io.github.ocean1547-ui/nspros-mcp-gateway` | 2026-12-14T214352958870 -> 2026-12-15T195333478242 | 78 changed, 3 removed | quiet |
| 2026-12-15 | `remote/io.github.magichourhq/magic-hour` | 2026-12-14T040126736622 -> 2026-12-15T195332630048 | 8 changed, 4 added | quiet |
| 2026-12-15 | `remote/com.toiseai/toise` | 2026-12-14T214354684995 -> 2026-12-15T195334660446 | 80 changed | quiet |
| 2026-12-15 | `remote/com.partstable/mcp` | 2026-12-14T040159692015 -> 2026-12-15T195335961207 | 5 changed (every tool) | quiet |
| 2026-12-15 | `remote/com.ortexo/mcp` | 2026-12-14T214352155541 -> 2026-12-15T195332668096 | 2 changed | quiet |
| 2026-12-15 | `remote/com.multicinesortega/cartelera` | 2026-12-14T214359098579 -> 2026-12-15T195334177245 | 1 changed | quiet |
| 2026-12-15 | `remote/net.hotelrefund/price-tracker` | 2026-12-14T040125605766 -> 2026-12-15T195331332977 | 1 changed | quiet |
| 2026-12-15 | `remote/fr.ip73/ip73` | 2026-12-14T214349409484 -> 2026-12-15T195332136576 | 2 changed | quiet |
| 2026-12-15 | `remote/app.vercel.fork-for-agents/fork` | 2026-12-14T214348710844 -> 2026-12-15T195331226124 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso.8` | 2026-12-14T214347838526 -> 2026-12-15T195330615576 | 4 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso-ads-manager` | 2026-12-14T214348535561 -> 2026-12-15T195330870531 | 5 changed | quiet |
| 2026-12-15 | `remote/com.enhancedint/shesmydoglady` | 2026-12-14T214349231931 -> 2026-12-15T195331376218 | 2 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso.5` | 2026-12-14T214347303101 -> 2026-12-15T195329456925 | 3 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso.14` | 2026-12-14T214347235004 -> 2026-12-15T195330626076 | 3 changed | quiet |
| 2026-12-15 | `remote/io.github.hermoso-ai/hermoso.15` | 2026-12-14T214347214331 -> 2026-12-15T195328887121 | 2 changed | quiet |
| 2026-12-15 | `remote/uk.firstmention.api/automaton` | 2026-12-14T214346826289 -> 2026-12-15T195329025905 | 36 changed, 4 added, 2 removed | quiet |
| 2026-12-15 | `remote/io.github.whiteknightonhorse/apibase` | 2026-12-14T214346606147 -> 2026-12-15T195327917076 | 15 removed | quiet |
| 2026-12-15 | `remote/com.doseedo/film-score` | 2026-12-14T040120425444 -> 2026-12-15T195327536840 | 2 changed | quiet |
| 2026-12-15 | `remote/io.l3r/mcp` | 2026-12-14T040152201520 -> 2026-12-15T195330225433 | 49 changed (every tool) | quiet |
| 2026-12-15 | `remote/io.kompare/search` | 2026-12-14T214421870059 -> 2026-12-15T195329349776 | 4 changed (every tool) | quiet |
| 2026-12-15 | `remote/dev.kitscout/kitscout` | 2026-12-14T214416236236 -> 2026-12-15T195326830182 | 1 changed | quiet |
| 2026-12-15 | `remote/pl.kiedysport/sport` | 2026-12-14T214407587103 -> 2026-12-15T195323611073 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.grzesir/botspot-trading` | 2026-12-14T214415283212 -> 2026-12-15T195322504383 | 1 changed | quiet |
| 2026-12-15 | `remote/io.github.Damien829/aipaygen` | 2026-12-13T085552377650 -> 2026-12-15T195323663130 | 13 changed, 92 added, 1 removed | review |
| 2026-12-15 | `remote/com.jojapi/sms-verify` | 2026-12-14T040144538994 -> 2026-12-15T195324635430 | 1 changed | quiet |
| 2026-12-15 | `remote/dev.pages.hodoyoku/japan-data` | 2026-12-14T214357677975 -> 2026-12-15T195320977682 | 2 added | quiet |
| 2026-12-15 | `remote/com.waypointrecruit.jobs/healthcare-jobs` | 2026-12-14T214358246759 -> 2026-12-15T195321311517 | 2 changed | quiet |
| 2026-12-15 | `remote/ru.arckep/mcp` | 2026-12-14T214352189683 -> 2026-12-15T195323820201 | 4 changed | quiet |
| 2026-12-15 | `remote/io.github.liad142/yedapo` | 2026-12-14T040137825969 -> 2026-12-15T195323426741 | 2 changed (every tool) | quiet |
| 2026-12-15 | `remote/com.enhancedint/es-luxury` | 2026-12-14T214352024401 -> 2026-12-15T195323633323 | 2 changed | quiet |

## Per operator

A few operators account for most of the changes, and many changes move only a number or an order: 113820 substantive, 53706 that changed only numbers (a catalogue counter ticking, a date), 1335 that only reordered a list. A number can still matter -- a price is one -- so this sorts the count, it excuses nothing. Grouped by hosted servers by registrable domain under the Public Suffix List (2026-09-24_13-26-36_UTC), private section included; npm servers by package. Approximate: it merges different customers of one host the list does not name, and splits an operator who uses several domains. Every event: [stats.json](stats.json).

| operator | changes | substantive | numbers only | reordered only |
|---|---|---|---|---|
| `pipeworx.io` | 91688 | 42347 | 49341 | 0 |
| `a2awire.com` | 4979 | 4979 | 0 | 0 |
| `nolimit-observatory.workers.dev` | 2341 | 2341 | 0 | 0 |
| `caseyjhand.com` | 607 | 607 | 0 | 0 |
| `modevc.com` | 568 | 568 | 0 | 0 |
| `hermoso.ai` | 477 | 476 | 1 | 0 |
| `revmesh2074.workers.dev` | 417 | 353 | 64 | 0 |
| `civai.co` | 407 | 407 | 0 | 0 |
| `socialloop.ai` | 319 | 319 | 0 | 0 |
| `sistaminuten.se` | 309 | 8 | 0 | 301 |
| `afbudsrejser.dk` | 308 | 8 | 0 | 300 |
| `akkilahdot.fi` | 308 | 8 | 0 | 300 |
| 13091 other operators | 66133 | 61399 | 4300 | 434 |
