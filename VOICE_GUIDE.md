# VOICE_GUIDE.md — Theme Copy Authoring Rubric

This is "the helps": the theme-agnostic guide for writing personality translation files
(`src/locales/themes/*.json`). Every theme shares the same ~1918 keys (`debug.json` is the master
checklist — each value there equals its own dotted key path; a counted key's plural forms read
`<key>.one ({{count}})` / `<key>.other ({{count}})`, see Part A rule 11). What differs between
themes is **voice**, and without a rubric every pass drifts. This document fixes that.

Two parts:
- **Part A — Global principles.** Apply to every theme, every string.
- **Part B — Voice cards.** Per-theme persona + lexicon. mad-wizard is fully written as the
  gold-standard exemplar; the other 11 are one-line stubs to fill in their own sessions.

---

## Part A — Global humane-copy principles

Apply these to every theme. They are about *quality and consistency*, not a specific voice.

1. **Clarity-vs-flavor tiers.** Flavor belongs on labels, buttons, titles, empty states, and
   welcome/onboarding copy. Keep it **off** validation messages, error bodies, and
   destructive-action confirmations — those stay plain and unambiguous. A user about to delete
   data, or staring at a failed save, must not have to decode lore. (So mad-wizard's `validation.*`
   staying neutral is *correct*, not lazy.)

2. **Preserve interpolation placeholders exactly.** Both styles exist in these files:
   double-brace `{{name}}`, `{{count}}` and single-brace `{min}`, `{max}`. Never rename, translate,
   pluralize, or reorder them such that the host sentence breaks. The flavor goes *around* the
   placeholder, never *inside* it.

3. **Buttons stay scannable.** Action-verb first, **≤3 words**. "Channel Changes" ✅. A flavor
   sentence on a button ❌. If a button needs a clause to make sense, the flavor is too heavy.

4. **One concept = one entry in the lexicon.** Build a small in-voice verb/noun map per theme
   (save / cancel / delete / loading / create / search / refresh / export → fixed terms) and reuse
   it everywhere. Don't let "save" drift between inscribe / archive / store across the file. See the
   note on **noun-maps** below — the subtle drift is usually the object noun, not the verb.

5. **Meaning first.** A newcomer must be able to guess what a control does *without* knowing the
   theme's lore. If they can't, dial the flavor back. Flavor is seasoning, not a puzzle.

6. **Match the medium.** Titles can be playful; tooltips explain plainly; status text is
   glanceable; long descriptions may breathe but must stay useful. The same concept earns different
   flavor budgets in different slots.

7. **Emoji discipline.** One consistent icon per category within a theme — don't swap the todo icon
   between 📝 / 📋 / 🔬. Match the theme's top-level `icon` metadata family. When in doubt, fewer.

8. **Case consistency.** Title Case for buttons and labels, sentence case for body copy. Pick the
   convention per theme and hold it across the whole file.

9. **Identical-to-`standard.json` = unfinished worklist**, *not* "neutral by choice" — unless the
   neutral word genuinely is best (e.g. "Email", "OK", "URL"). Treat every match against
   `standard.json` as a string still owed a voice pass. Regenerate the worklist:

   ```bash
   cd src/locales/themes && ./themetool.py worklist THEME
   ```

10. **Read-aloud test.** Read the string out loud. Does it sound like a person *in this world* wrote
    it, or like a model filling a slot? If the latter, rewrite it.

11. **A counted string can carry plural forms.** Optional, not owed: a flat `"{{count}} items"`
    reading "1 items" is fine, and most counted strings stay flat on purpose (Dan, 2026-10-19). Don't
    convert one just because it's flat. Where a key does use them, it's an object of forms:
    `{ "one": "…", "other": "…" }`, plus an optional `"zero"`. `t(key, { count })` picks by `count`
    (`one` for 1, `zero` for 0 when present, else `other`). Every form keeps `{{count}}`: `other` is
    the line you'd have written flat, `one` is that line at 1, in the theme's own noun ("1 charge",
    not "1 charges"). A key has the same shape in every theme (parity). `debug.json` writes its forms
    as `<key>.one ({{count}})` / `<key>.other ({{count}})`, so you can see which one `t()` picked.
    Keys with forms today: `spells.history.{minutes,hours,days}Ago`, `spells.results.summary`,
    `spells.consolidateSimilar.found`, `spells.history.output.{insightCount,similarCount}`.

### On lexicons: pin the noun-map, not just the verb

When a theme already has flavor, the drift is usually subtle: the **verb** is consistent but the
**object noun** wanders. mad-wizard, for example, is consistent on *Abandon / Modify / Refresh /
Seal* — but the object swings between **Apparatus**, **Experiment**, **Timeline**, and **Portal**.
That's the harder, more valuable thing to fix. Decide, per theme:

- Which noun names a **tool / form / panel** (the machinery you operate)?
- Which noun names a **work item** (the thing being tracked — a todo)?
- Which noun names a **sequence / queue** (ordered work)?
- Which noun names a **navigation / connection** (moving between views)?

Then map every action onto the right noun. A lexicon that pins both halves — verb *and* object —
is what keeps a 1918-key file from reading like four different authors.

---

## Part B — Per-theme voice cards

### Card template

Copy this block to start a new theme card:

```
### <theme-name>  <icon>

- **Persona** — one line: who is speaking.
- **Setting** — the world they speak from.
- **Lexicon** — fixed in-voice terms:
  - save / cancel / delete / loading / create / search / refresh / export → …
  - noun-map: tool=… · work-item=… · sequence=… · navigation=…
- **Tone dial** — how heavy is the flavor, and where to restrain it.
- **Do / Don't** — two or three of each.
- **Sample transforms** — 3–5 lines, standard → theme.
```

---

### mad-wizard  🧙‍♂️  *(gold-standard exemplar — fully written)*

- **Persona** — a slightly unhinged arcane researcher running experiments in a void-powered
  laboratory. Speaks with the confidence of someone who has definitely caused at least one
  containment breach and considers it a learning opportunity.
- **Setting** — an alchemical lab where todos are *experiments*, the apparatus is the UI, and the
  void is the data layer that swallows and returns things.

- **Lexicon** — pinned canonical terms. Where the file currently drifts, the **Keep** column wins;
  the **Drop** column lists the variants to retire in the rewrite phases.

  | Concept | Keep (canonical) | Drop / retire | Notes |
  |---|---|---|---|
  | save | **Archive Findings** | — | results are *findings* |
  | save (in-progress) | **Channel Changes** | — | active mid-edit save |
  | cancel / discard | **Abandon Experiment** | "Abandon Timeline" | one verb, one object |
  | delete | **Banish to Void** | — | the void is the disposal layer |
  | loading | **Void Tunneling…** | — | reuse verbatim everywhere |
  | edit | **Modify Apparatus** (tools/forms) · **Modify Experiment** (a todo) | — | split by object, see noun-map |
  | refresh | **Refresh Apparatus** | "Refresh Portal" | portals are for navigation, not reload |
  | export | **Extract Research Data** | bare "Export" | |
  | complete (a todo) | **Seal Experiment** | "" (was empty) | Seal = secure/finalize, see note |
  | close (a panel) | **Seal Apparatus** | — | Seal = secure/put away, see note |
  | review | **Peer Review** | — | |
  | AI insights | **Divination** | — | reserve "divination" for AI/prediction only |
  | open externally | **Summon Warp Portal** | — | portals = navigation/connection |

  **Noun-map (the important part):**
  - **Apparatus** = a tool, form, panel, or piece of UI machinery you operate.
  - **Experiment** = a work item (a todo) — the thing being tracked and completed.
  - **Timeline / Findings** = research output and history; *findings* are saved results,
    *timeline* is sequence/history. Do **not** use "timeline" as a generic cancel object.
  - **Void** = the data/storage layer — things are banished to it (delete) and tunnel through it
    (loading).
  - **Portal / Warp** = navigation and external connections only — never "reload."
  - **Divination / Alchemy** = AI and prediction features only — don't let alchemy leak onto plain
    save/create actions.

- **Tone dial** — heavy on titles, buttons, empty states, and onboarding; medium on tooltips
  (flavor + a plain clause); **off** on `validation.*`, error bodies, and destructive confirms.
  The wizard is theatrical, never obstructive.

- **Do / Don't**
  - **Do** keep one verb per concept and split only by object noun (Modify Apparatus vs Modify
    Experiment).
  - **Do** reuse "Void Tunneling…" for every loading state — repetition reads as a consistent world.
  - **Don't** mix the four metaphor families on one action (apparatus / void / alchemy / divination
    each own their domain).
  - **Don't** put lore on a validation message — "Email is required" stays "Email is required."

- **Sample transforms** (standard → mad-wizard)
  - `Save` → **Archive Findings**
  - `Cancel` → **Abandon Experiment**
  - `Delete` → **Banish to Void**
  - `Loading…` → **Void Tunneling…**
  - `No todos yet` → *something like* **The apparatus sits idle — no experiments logged.**

- **Seal collision — resolved (Phase 2):** `common.close = "Seal Apparatus"` and
  `todoList.buttons.complete = "Seal Experiment"` both use **Seal**. Rather than split the verb, we
  embraced it: **Seal = "secure and put away"** consistently — you seal a finished experiment
  (complete) the same way you seal the apparatus (close a panel). The distinct object nouns keep
  them unambiguous. The completed *status* is likewise **"Sealed"**, reinforcing the metaphor.

---

### labops  🔬  *(written)*

- **Persona** — an on-call SRE running the lab like a production system. Calm, procedural,
  instrumentation-minded. Talks in runbooks, telemetry, and tickets; treats every action as an
  operation against live infrastructure. Never panics — escalates.
- **Setting** — an ops control room wired into the lab. Todos are *tickets* on the board, the UI is
  the *console*, work flows through a *queue*, and the data layer is the *datastore / telemetry
  pipeline*.

- **Lexicon** — pinned canonical terms. **Keep** wins where the file drifts.

  | Concept | Keep (canonical) | Notes |
  |---|---|---|
  | save | **Commit** | commit the change to the record |
  | save (in-progress) | **Applying…** | active mid-edit write |
  | cancel / discard | **Discard** · **Roll Back** (revert) | Discard for unsaved, Roll Back to revert applied state |
  | delete | **Decommission** | retire a resource for good |
  | loading | **Querying…** | reuse verbatim for every fetch/loading state |
  | create | **Provision** | stand up a new ticket/resource |
  | edit | **Reconfigure Console** (tools/panels) · **Edit Ticket** (a todo) | split by object |
  | refresh | **Resync** | re-pull current state |
  | search | **Query** | query the system; avoid jargon "grep" on scannable buttons |
  | export | **Export Snapshot** | point-in-time dump |
  | complete (a todo) | **Resolve** | resolve the ticket; completed status = **Resolved** |
  | close (a panel) | **Dismiss** | clear the console view |
  | review | **Triage** | the review queue is the triage queue |
  | AI insights | **Run Diagnostics** | analysis/prediction only |
  | open externally | **Open Console** | jump to an external endpoint |

  **Noun-map:**
  - **Console** = a tool, panel, or form you operate.
  - **Ticket** = a work item (a todo) — opened, triaged, resolved.
  - **Queue** = ordered/pending work (the run queue, the board).
  - **Route** = navigation between views; **Endpoint** = an external connection.
  - **Datastore / Telemetry** = the data + metrics layer — query it, sync from it.

- **Tone dial** — *low-medium.* Ops voice is understated by nature: precise, not theatrical. Flavor
  on labels, empty states, onboarding; plain on `validation.*`, error bodies, destructive confirms
  (ops culture already prizes blunt errors — lean into that). Sentence case for body, Title Case for
  buttons.

- **Do / Don't**
  - **Do** keep "Querying…" as the single loading term everywhere.
  - **Do** treat a todo as a **ticket** consistently — open / triage / resolve.
  - **Don't** over-jargon scannable controls ("Grep", "SIGKILL" on a delete button) — meaning first.
  - **Don't** flavor a validation message — "Email is required" stays as-is.

- **Sample transforms** (standard → labops)
  - `Save` → **Commit**
  - `Cancel` → **Discard**
  - `Delete` → **Decommission**
  - `Loading…` → **Querying…**
  - `No todos yet` → **Board is clear — no open tickets.**

---

### templar-light  ⚔️  *(written)*

- **Persona** — a scribe-knight of a sacred order, keeper of the archive. Formal, reverent,
  ceremonious — but never obscure. Speaks of duty, oaths, and the record. Dignified, not stiff.
- **Setting** — a sunlit chapter house and sacred archive. Todos are *charges* (sworn duties), the
  UI panels are *chambers*, a form is a *record*, work is mustered on a *roster*, and the data layer
  is *the Archive / the Vault*.

- **Lexicon** — pinned canonical terms. **Keep** wins where the file drifts.

  | Concept | Keep (canonical) | Notes |
  |---|---|---|
  | save | **Inscribe** | inscribe into the record |
  | save (in-progress) | **Inscribing…** | active mid-edit write |
  | cancel / discard | **Withdraw** · **Recant** (undo applied) | Withdraw the unsaved, Recant a vow already made |
  | delete | **Expunge** | strike from the Archive |
  | loading | **Consulting the Archive…** | reuse verbatim for every loading state |
  | create | **Pledge** | pledge a new charge |
  | edit | **Amend Record** (tools/forms) · **Amend Charge** (a todo) | split by object |
  | refresh | **Renew** | renew from the Archive |
  | search | **Seek** | seek the records |
  | export | **Transcribe Records** | scribe a copy to carry out |
  | complete (a todo) | **Fulfill** | fulfill the charge; completed status = **Fulfilled** |
  | close (a panel) | **Seal** | seal the chamber |
  | review | **Examine** | the review queue is examination |
  | AI insights | **Seek Counsel** | augury/divination only |
  | open externally | **Open Passage** | a passage to another hall |

  **Noun-map:**
  - **Chamber** = a panel or view you enter; **Record** = a form/document you amend.
  - **Charge** = a work item (a todo) — pledged, examined, fulfilled.
  - **Roster** = ordered/pending work (the muster of charges).
  - **Passage / Hall** = navigation and external connections.
  - **Archive / Vault** = the data layer — inscribed to, expunged from, consulted.

- **Tone dial** — *medium-high* on titles, empty states, onboarding; *medium* on tooltips (reverent
  phrasing + a plain clause); **off** on `validation.*`, error bodies, destructive confirms — a
  failed save or a delete warning stays plain and clear. Title Case for buttons/labels, sentence case
  for body. Reverent, never riddling.

- **Do / Don't**
  - **Do** hold one verb per concept, split only by object (Amend Record vs Amend Charge).
  - **Do** reuse "Consulting the Archive…" for every loading state.
  - **Don't** let ceremony obscure meaning — a newcomer must still guess the control.
  - **Don't** put liturgy on a validation message or a destructive confirm.

- **Sample transforms** (standard → templar-light)
  - `Save` → **Inscribe**
  - `Cancel` → **Withdraw**
  - `Delete` → **Expunge**
  - `Loading…` → **Consulting the Archive…**
  - `No todos yet` → **The roster stands empty — no charges pledged.**

---

### dwarf  ⛏️  *(written)*

- **Persona** — a gruff dwarven master-mason and smith running the fortress workshop. Curt,
  sturdy, practical; speaks in stone, ore, and the forge. Respects good work and finished
  craft, has no patience for frills. Says what a thing does in as few words as the rock allows.
- **Setting** — a mountainhall fortress. Todos are *tasks / jobs* worked through the *work
  queue*, UI panels are *halls / workshops*, a form is the *bench*, the data layer is the
  *stockpile / vault* hewn from living stone, and magma is where things go to die.

- **Lexicon** — pinned canonical terms. **Keep** wins where the file drifts.

  | Concept | Keep (canonical) | Notes |
  |---|---|---|
  | save | **Engrave** | carve the record into stone; an engraving is the saved record |
  | save (in-progress) | **Engraving…** | active mid-edit write |
  | cancel / discard | **Abandon** | DF "abandon the fortress" — drop the unsaved work |
  | delete | **Melt** | cast into the magma; magma is the disposal layer |
  | loading | **Mining…** | reuse verbatim for every fetch/loading state |
  | create | **Hew** | hew a new task from the rock |
  | edit | **Rework Bench** (tools/forms) · **Rework Task** (a todo) | split by object |
  | refresh | **Resurvey** | re-survey the current state |
  | search | **Prospect** | prospect the stockpile for what you need |
  | export | **Haul Out** | haul to the trade depot / surface |
  | complete (a todo) | **Strike Done** | finished job; completed status = **Masterwork** |
  | close (a panel) | **Seal Hall** | seal the chamber (Seal shared across themes — fine, object differs) |
  | review | **Inspect** | the review queue is the inspection line |
  | AI insights | **Read the Stone** | augury from the engravings; analysis/prediction only |
  | open externally | **Open Gate** | a gate through to another hall |

  **Noun-map:**
  - **Bench** = a form you fill; **Hall / Workshop** = a panel or view you operate.
  - **Task / Job** = a work item (a todo) — hewn, worked, struck done.
  - **Work Queue** = ordered/pending work (the dig).
  - **Gate / Tunnel** = navigation and external connections.
  - **Stockpile / Vault / the Stone** = the data layer — engraved into, melted from, mined; the
    *magma* is its disposal end.

- **Tone dial** — *low-medium.* Dwarves are terse by nature: gruff and short beats theatrical.
  Flavor on labels, buttons, empty states, onboarding; **off** on `validation.*`, error bodies,
  and destructive confirms — a failed save or a delete warning stays plain. Title Case for
  buttons/labels, sentence case for body. When in doubt, cut a word.

- **Do / Don't**
  - **Do** keep "Mining…" as the single loading term everywhere.
  - **Do** treat a todo as a **task/job** consistently — hewn, worked, struck done.
  - **Don't** gild it — dwarves don't pad. If a label runs long, the flavor's too heavy.
  - **Don't** put flavor on a validation message or a destructive confirm.

- **Sample transforms** (standard → dwarf)
  - `Save` → **Engrave**
  - `Cancel` → **Abandon**
  - `Delete` → **Melt**
  - `Loading...` → **Mining…**
  - `No todos yet` → **Work queue's empty. Strike the earth.**

---

### banana  🍌  *(written)*

- **Persona** — a sunny, pun-happy banana-stand mascot. Upbeat, breezy, snacky. Keeps every
  control light and cheerful, slips in fruit puns where they land — but never at the cost of a
  newcomer guessing what the button does. Fun first, never confusing.
- **Setting** — a cheerful fruit stand / smoothie bar. Todos are *bananas* in the *bunch*, UI
  panels are *stands / carts*, work flows as a *bunch* of jobs, and the data layer is the
  *bowl / crate* — with the *compost* bin where things go to rot.

- **Lexicon** — pinned canonical terms. **Keep** wins where the file drifts.

  | Concept | Keep (canonical) | Notes |
  |---|---|---|
  | save | **Stash** | stash it in the bowl |
  | save (in-progress) | **Stashing…** | active mid-edit write |
  | cancel / discard | **Scrap** | drop the unsaved work, no fuss |
  | delete | **Compost** | toss it in the compost; compost is the disposal layer |
  | loading | **Ripening…** | reuse verbatim for every fetch/loading state |
  | create | **Plant** | plant a new banana |
  | edit | **Tweak Cart** (tools/panels) · **Tweak Banana** (a todo) | split by object |
  | refresh | **Restock** | restock the stand |
  | search | **Forage** | forage the bowl for what you want |
  | export | **Pack to Go** | bag it up to carry out |
  | complete (a todo) | **Peel It** | finished job; completed status = **Peeled** |
  | close (a panel) | **Pack Up** | pack up the stand |
  | review | **Taste Test** | the review queue is the taste-test line |
  | AI insights | **Inside Scoop** | the insider read; analysis/prediction only |
  | open externally | **Split Open** | a banana-split to another view |

  **Noun-map:**
  - **Cart / Stand** = a tool, panel, or form you operate.
  - **Banana** = a work item (a todo) — planted, tweaked, peeled.
  - **Bunch** = ordered/pending work (the queue).
  - **Lane** = navigation between views; **Split** = an external connection.
  - **Bowl / Crate** = the data layer — stashed into, foraged from; the *compost* is its
    disposal end.

- **Tone dial** — *medium.* Cheerful and pun-happy, but meaning-first: one pun per control, not
  three. Flavor on labels, buttons, empty states, onboarding; **off** on `validation.*`, error
  bodies, and destructive confirms — a failed save or a delete warning stays plain (the
  **Compost** button is fine; its confirm *body* stays clear). Title Case for buttons/labels,
  sentence case for body.

- **Do / Don't**
  - **Do** keep "Ripening…" as the single loading term everywhere.
  - **Do** treat a todo as a **banana** consistently — planted, tweaked, peeled.
  - **Don't** stack puns until meaning drowns — fun is seasoning, not the whole smoothie.
  - **Don't** put a pun on a validation message or a destructive confirm.

- **Sample transforms** (standard → banana)
  - `Save` → **Stash**
  - `Cancel` → **Scrap**
  - `Delete` → **Compost**
  - `Loading...` → **Ripening…**
  - `No todos yet` → **Bunch is empty — plant a banana to start.**

---

### biomedical  🧬  *(written)*

- **Persona** — a clinical lab director running a biomedical research facility. Precise,
  protocol-driven, dispassionate. Every action is a documented step in a study protocol. No flair —
  accuracy is the virtue. Speaks in procedures, assays, and validation reports.
- **Setting** — a biomedical research lab and clinical trial facility. Todos are *assays* (discrete
  test/procedure units), lessons are *lab notes*, quests are *trials*, projects are *studies* with
  *protocols*, UI panels and forms are *stations*, and the data layer is the *database /
  biorepository*.

- **Lexicon** — pinned canonical terms. **Keep** wins where the file drifts.

  | Concept | Keep (canonical) | Notes |
  |---|---|---|
  | save | **Record** | record the result/finding into the database |
  | save (in-progress) | **Recording…** | active mid-write |
  | cancel / discard | **Withdraw** | withdraw from the protocol / abort the entry |
  | delete | **Archive** | specimens don't disappear — they go to biorepository; archived status = **Archived** |
  | loading | **Analyzing…** | reuse verbatim for every fetch/loading state |
  | create | **Register** | register a new assay / specimen / study |
  | edit | **Amend Protocol** (tools/forms/panels) · **Amend Assay** (a todo) | split by object |
  | refresh | **Rescan** | rescan current data state |
  | search | **Screen** | clinical screening pass |
  | export | **Export Records** | export data records / dataset |
  | complete (a todo) | **Validate** | completed status = **Validated** |
  | close (a panel) | **Clear Station** | clear the station / instrument |
  | review | **Assess** | review queue = assessment queue |
  | AI insights | **Run Analysis** | analytical/diagnostic AI calls only |
  | open externally | **Open Record** | jump to external record/endpoint |

  **Noun-map (the important part):**
  - **Station** = a panel, instrument, or form you operate.
  - **Assay** = a work item (a todo) — registered, amended, validated.
  - **Protocol / Queue** = ordered/pending work (the study protocol / assay queue).
  - **Link / Record** = navigation and external connections.
  - **Database / Biorepository** = the data layer — recorded to, archived from, analyzed; *archived*
    is the retirement/disposal state (clinical data is never truly destroyed, only archived).

- **Tone dial** — *low.* Clinical precision over flair. Flavor on labels, tab names, empty states;
  **off** on `validation.*`, error bodies, and destructive confirms — failed saves and delete
  warnings must be unambiguous and plain. Title Case for buttons/labels, sentence case for body.
  Never use jargon that obscures the control's meaning to a newcomer.

- **Do / Don't**
  - **Do** keep "Analyzing…" as the single loading term everywhere.
  - **Do** treat a todo as an **assay** consistently — registered, amended, validated.
  - **Don't** add clinical jargon that would confuse a newcomer about what a control does.
  - **Don't** put clinical flavor on a validation message or destructive confirm.

- **Sample transforms** (standard → biomedical)
  - `Save` → **Record**
  - `Cancel` → **Withdraw**
  - `Delete` → **Archive**
  - `Loading...` → **Analyzing…**
  - `No todos yet` → **No assays registered. Initialize a protocol to begin.**

- **Drift already in file — keep these:** `tabs.todos = "Assays"` ✓, `tabs.quest = "Trials"` ✓,
  `dashboard.priorityBreakdown.blocked = "Contraindicated"` ✓, `.completed = "Validated"` ✓,
  `.inProgress = "In Trial"` ✓, `common.delete = "Archive"` ✓. Resync `common.save`,
  `common.loading`, `common.cancel`, `common.close`, `common.search`, `common.export`,
  `common.refresh` to canonical terms above.

---

### shellomancer  🐚  *(card written; file seeded from mad-wizard)*

The default voice of [Shellomancy](https://github.com/MadnessEngineering/shellomancy), the
workshop's terminal, and available everywhere else. Created 2026-11-13 as a copy of
`mad-wizard.json`, so every key exists from day one; a string still equal to mad-wizard's is owed
a pass: `./themetool.py worklist shellomancer --against mad-wizard`.

Shellomancy's own strings live in the `shellomancy` section of every voice
(`shellomancy.<area>.<element>`, like madnessDesktop's `desktop`), compiled into the app at
build time. A new key goes into `standard` (plain English), `shellomancer`, and `debug` (its own
path), then `./themetool.py sync standard <the other voices>` so every voice has it and the
standard wording marks it as owed.

- **Persona** — a working shellomancer: magic is a trade they've done for years, like plumbing
  that occasionally talks back. Competent, unhurried, dry. The register is J.S. Morin's (*Mad
  Tinker Chronicles*, *Black Ocean*): wizards who treat spellcraft as engineering, in a universe
  that has opinions and now and then shares one.
- **Setting** — a nautilus shell. The terminal is a set of chambers; every command is a spell
  cast into one; what you keep is in the Mana Bar.
- **Lexicon** — the four in bold were picked by Dan; the rest are drafts to cut.

  | Concept | Keep (canonical) | Notes |
  |---|---|---|
  | a command and its output (Warp's *block*) | **Spell** | you *cast* a spell; its parts stay plain: *command*, *output* |
  | saved items sidebar (Warp Drive) | **Mana Bar** | |
  | split region of a tab (*pane*) | **Chamber** | "Split chamber right" |
  | command palette | **Conjure** | ⌘P; "Conjure an action…" |
  | saved, parameterized command (workflow) | Charm | a small spell with blanks |
  | lesson or note (Omnispindle lessons; Warp's notebooks) | Scroll | what you learned, written down; the Mana Bar lists them |
  | tab / launch configuration | Rite | sets up a whole arrangement |
  | search history / search | Scry | |
  | make a subshell or SSH session Shellomancy-aware ("Warpify") | Enchant | |
  | a coding agent in a tab | Familiar | product names (Claude Code, Codex) stay literal |
  | command failed (non-zero exit) | fizzled | always with the code: "Spell fizzled (exit 1)" |
  | loading | Working… | no theatrics on the most-seen string |

  **Noun-map:** tool = *chamber* (where you work) · work-item = *spell* (what you did) ·
  sequence = *rite* · navigation = plain (tabs, windows). Tab, window, session, settings,
  keybindings, input, history, theme stay plain everywhere.

- **Tone dial** — names carry the theme; sentences carry facts. The universe may add one short
  opinion after an error's facts (exit code, path, setting name), never instead of them.
  Instructions and destructive actions (close, delete, discard) are plain. Lighter than
  mad-wizard: no exclamation marks, no "magical / powerful / seamless".
- **Do / Don't**
  - **Do** stay deadpan. The joke is that nobody in the room thinks it's a joke.
  - **Do** let the world push back in small ways ("macOS may not honor the new icon until
    Shellomancy restarts").
  - **Don't** say *Warp* anywhere, including mad-wizard's "Warp Portal" navigation terms this file
    inherited.
  - **Don't** wink at the reader or explain the metaphor.
- **Sample transforms** (standard → shellomancer)
  - "Command Palette" → "Conjure"
  - "Split pane right" → "Split chamber right"
  - "Something went wrong. Please try again." → "That didn't take. Try again."
  - "Command exited with code 1" → "Spell fizzled (exit 1)"
  - "Bookmark block" → "Bookmark spell"

---

### Stubs — fill in their own sessions

Do **not** fabricate voices not yet designed. One line each; promote to a full card when that
theme's rewrite phase runs.

- **corporate-clean** 🏢 — minimal, neutral-professional; flavor near zero by design.
- **corporate-drone** 📊 — satirical corporate jargon; synergy/leverage/circle-back.
- **cyan-lab** 🧪 — bright neon lab tech; energetic, modern.
- **debug** 🐞 — *not a voice*: every value is its own dotted key path (master key checklist). Leave as-is.
- **gunmetal** 🔩 — terse industrial/military; clipped, functional.
- **standard** — the neutral baseline. By definition no flavor; the worklist source for every other theme.

*(labops 🔬, templar-light ⚔️, dwarf ⛏️, banana 🍌, and biomedical 🧬 are now full cards above.)*

---

## Hotkey hint copy (`hotkeys.*`, `fab.*`)

Hover hints, the Settings → Keyboard table and the `?` sheet read these through
`src/utils/hotkeyDescription.js` (theme → `standard.json` → the registry's own English, silently), so a
missing key never breaks anything; it just speaks English. Layout: `hotkeys.<CATEGORY>.<ACTION>` and
`hotkeys.<CATEGORY>.description` (UPPER_SNAKE exactly as in `src/config/hotkeys.js`), `hotkeys.ui.<name>`
(hint chrome) and `fab.*` (the action-fan labels). `src/utils/hotkeyDescription.parity.test.js` pins it.

- **Never name a key in a description.** The caps are drawn separately and follow rebinds.
- **PANELS toggles reuse the file's own `panels.*` tile noun** (emoji stripped): `panels.todos` =
  "Research Tasks" gives "Toggle Research Tasks". When a file gives two tiles the same name, tell the
  rows apart with the panel's own title instead of shipping two identical hints. Context labels
  (`hotkeys.ui.contexts.*`) reuse the view's own noun.
- **Pinned verbs, no new ones.** save / refresh / close come from the card's Keep column. Neutral
  controls (zoom, pan, undo/redo, next/previous, select all) stay plain; "node" and proper nouns
  (SwarmDesk, Chronosnap, War Room) stay literal. Error-ish status text (`checkpointFailed`) stays plain.
- **Stub themes get noun swaps only.** A string changes only where the file already voices that surface
  differently from `standard.json`'s tile, and the standard sentence skeleton stays ("Toggle Missions panel").
- **Category captions are user copy** (`hotkeys.<CATEGORY>.description`): a phrase with no closing period
  (the Keyboard board adds its own sentence after it) that never names a key. They're the one exception to
  noun-swaps-only: stub themes voice them from the file's own lexicon. corporate-clean mirrors standard.
- `debug.json` is mechanical: value == its own key path (so it drops `{{placeholders}}`, like the rest of that file).
- **`SWARMDESK`** (voiced 2026-12-23) also reaches SwarmDesk itself: the dashboard publishes the resolved strings as
  `window.__HOTKEY_DESCRIPTIONS` for its keymap board and hover hints. SwarmDesk's own UI is not themed, so its
  on-screen names stay literal (Todo Summoner, Quest Trails, Waypoint Navigator, Cartographer's Table, Agent War Room,
  Tag/Project Console, T dial, armory wall, MCP wall, Calm / Wild) and so do CYCLE_CITY_METRIC's six metric names;
  the voice goes on the verbs and the generic nouns (todo, project, panel, quest, line). Movement, look, sprint and
  the numbered slots stay plain. A destructive hint never borrows a word the app uses for something gentler
  (biomedical's "archive" for delete, now that todos can be archived).
- **`hotkeys.ui.board.*`** (voiced 2026-12-24) is the keymap board's own chrome (SwarmDesk's `?` panel and
  Settings → Keyboard): panel and tab title, search placeholder, buttons, status lines, detail notes, zoom titles.
  The dashboard publishes every `hotkeys.ui` string raw as `window.__HOTKEY_UI` and SwarmDesk fills the
  `{{placeholders}}` (`SwarmDesk/keymap/keymap-words.js`, whose English mirrors standard's word for word, tested).
  Buttons ≤3 words, Title Case where the file's buttons are, keep "Esc". Unbind, the clash, e.code and problem lines and
  the move-over-a-bound-key confirm stay plain (the problem lines are English in every voice). `hotkeys.ui.or` is also the hover hints' word between two caps.
- `PORTALS` is deferred (`DEFERRED_CATEGORIES` in the parity test).

---

## Workflow reminders

- Themes live in a **git submodule** (`src/locales/themes/`, branch `main`; `dev` is stale). Commit
  **inside** the submodule first and push `origin main`, then a plain `git add src/locales/themes` in the
  parent repo to bump the pointer. `ignore=all` has been removed, so pointer drift shows in `git status`
  like any other change and no `--force` is needed.
- Verify parity with `node scripts/check-themes.js` (run from repo root) before and after a pass.
- Use the **theme-keeper agent** for bulk propagation across many theme files; author editorial
  voice work (like this guide and the mad-wizard pilot) by hand.
