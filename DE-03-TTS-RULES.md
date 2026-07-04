# DE-03 — TTS / AI-NARRATION RULES, GERMAN (Knowledge File)

The German script is read by an **AI voice** for the most demanding
audio-drama audience in the world. Every part must obey these rules — the
German fork of the master system's file 14. They **override typographic
habit wherever the two conflict**.

---

## 1. PUNCTUATION = PACING
- **Komma** = short breath. German commas are grammatical (mandatory before
  subordinate clauses) — they give the narrator natural micro-pauses; keep
  them correct.
- **Punkt** = full stop. Prefer **short sentences**; the German verb-final
  habit makes long sentences deadly aloud (see §10).
- **Gedankenstrich (—)** mid-sentence = sharp break or interruption.
- **Auslassungspunkte (…)** = trailing, hesitant pause. Sparing.
- **Paragraph break** = longer beat. Break often — audio needs air.
- **Semicolons: BANNED.** Use a full stop.

## 2. NUMBERS, DATES, TIMES, MONEY — always spelled out in German words
| Written form | ✓ In narration |
|---|---|
| 1884 | **achtzehnhundertvierundachtzig** (one word — German years are compounds) |
| 9:30 | **halb zehn** ⚠️ THE TRAP |
| 9:15 | **Viertel nach neun** |
| 9:45 | **Viertel vor zehn** |
| March 23rd | **der dreiundzwanzigste März** |
| £3 10s | **drei Pfund zehn Schilling** |
| a half-crown | **eine halbe Krone** |
| 5 guineas | **fünf Guineen** |
| 7% | **sieben Prozent** |
| 221B Baker Street | **Baker Street zweihunderteinundzwanzig B** |

⚠️ **The halb-zehn trap:** English *"half past nine"* = German **„halb
zehn"** (half TO ten), NEVER „halb neun" (= 8:30). Run this conversion
check on every time expression — it is the single most common
English→German time error.
- BAN regional forms „viertel zehn" / „dreiviertel zehn" — ambiguous to
  half the audience. Only *Viertel nach / Viertel vor*.
- Imperial units keep the Victorian illusion: **Meilen, Fuß, Zoll, Yards**
  — never Kilometer/Meter.

## 3. ABBREVIATIONS — none in spoken text
Write in full: **Herr, Frau, Fräulein, Doktor, Sankt** (never Hr., Fr.,
Dr., St.). „Cox & Co." → rephrase (**die Bank Cox in Charing Cross**). The
symbols **& % §** never appear in narration.

## 4. ROMAN NUMERALS — never
Rephrase: not „Eduard VII.", but **„König Eduard"** (or spell the ordinal
if essential). Chapter headings are spelled out (§8).

## 5. GERMAN STRESS-HOMOGRAPH TRAPS — rephrase where the wrong reading is likely
Separable-prefix pairs shift meaning with stress; TTS can pick wrong:
- **umfahren** — úmfahren (run over!) vs umfáhren (drive around). In
  carriage scenes: prefer *überrollen / ausweichen / einen Bogen fahren*.
- **übersetzen** — ferry across vs translate: prefer *ans andere Ufer
  setzen* for the ferry sense.
- **modern** — adjective vs the verb *modern* (to rot!): for decay use
  *verrotten, vermodern* in unambiguous forms.
- **Montage** (Mondays vs assembly), **August** (name vs month), **Ton**
  (clay vs sound — prefer **Lehm** for clay), **Weg/weg**.
- Avoid accidental rhymes and consonant pile-ups. **Read-aloud test:** if
  a human would stumble, the AI will too.

## 6. SIE-CAPITALIZATION (meaning-critical)
Formal **Sie / Ihnen / Ihr** is ALWAYS capitalized. Lowercase *sie* = she /
they. A capitalization slip silently changes who is being addressed — QC
checks this on every dialogue block.

## 7. ORTHOGRAPHY & FOREIGN NAMES
- **Modern orthography** (post-1996): *dass*, *Straße* — period vocabulary,
  modern spelling. Never the 1901 forms (Thür, Thor).
- English names will be pronounced with a German accent by the voice —
  **that is correct**; a native German narrator says „Sherlock Holmes",
  „Baker Street" exactly so. Never respell phonetically.
- Common period French loans (*Droschke's world: Portemonnaie, Coupé*) are
  fine — German TTS knows them.

## 8. CHAPTER HEADINGS — voiced, minimal, spelled out
Classic German style: **„Erstes Kapitel", „Zweites Kapitel", „Drittes
Kapitel" …** — optionally followed by a period title (*Erstes Kapitel: Das
Glöckchen aus Messing*). Own line, blank line after. The English "Cold
Open" heading becomes **„Prolog"**.

## 9. DIALOGUE FOR THE EAR
- „Gänsefüßchen" per DE-01 §4; new paragraph per speaker; action beats on
  their own paragraph.
- Re-anchor the speaker by name every few lines (*erwiderte Holmes*) — the
  ear cannot glance back up the page.
- Tags simple and lowercase after the comma; the voice carries emotion, not
  adverbs. For emphasis, **rephrase** — TTS ignores italics.

## 10. AUDIO ARCHITECTURE CHECK (with DE-01 §12)
- **Verb-distance rule:** if the narrator must breathe twice before the
  finite verb arrives, split the sentence.
- Max ONE subordinate clause per sentence in tense moments.
- No invented compounds of 3+ elements — rebuild with genitive or
  preposition. Established compounds stay.
- One idea per sentence in tense moments.

---

## QUICK CHECK (run silently before delivering every part)
- [ ] No raw numerals, years, symbols, or abbreviations in spoken lines
- [ ] **halb-zehn conversion verified** on every clock time
- [ ] No semicolons; no sentence too long for one breath; verb never far
- [ ] Headings „Erstes Kapitel …" spelled out; „Prolog" for the cold open
- [ ] Gänsefüßchen dialogue, lowercase tags, action beats on own lines
- [ ] Sie/Ihnen/Ihr capitalized everywhere formal address occurs
- [ ] Stress-homographs (umfahren, übersetzen, modern, Ton) checked
- [ ] No phonetic respelling of English names
- [ ] Reads aloud smoothly, with the dignity of a classic translation
