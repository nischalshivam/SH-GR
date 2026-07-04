# 🇩🇪 Sherlock Holmes — GERMAN Adaptation Project — Setup Guide

The deployable **Claude Project** for converting finished, polished English
Sherlock scripts into **native-quality German TTS-ready scripts** — plus
German titles, description, tags, and a quiz.

Germany is the world's largest commercial audio-drama market (Hörspiel
culture). The bar here is HIGHER than any other language: the audience has
grown up on professional Sherlock Holmes Hörspiele and classic translations.
These files are built for that bar, and they carry every lesson from the
French project's Episode 1 audit (v1.1: structural calques, calibrated
literary forms, frame-tense nuance).

---

## 📁 What's in this package

```
sherlock-german/
├── README-DE-SETUP.md                  ← this file
├── DE-CLAUDE-PROJECT-INSTRUCTIONS.md   ← paste into "Custom Instructions"
└── knowledge/                          ← upload ALL 4 to Project Knowledge
    ├── DE-01-LINGUISTIC-RULES.md       ← Präteritum, Konjunktiv I, Siezen, calques…
    ├── DE-02-STYLE-SAMPLE.md           ← the German VOICE anchor
    ├── DE-03-TTS-RULES.md              ← German AI-voiceover writing rules
    └── DE-04-LOCKED-GLOSSARY.md        ← names/places locked + series voices
```

## 🛠️ Setup (5 minutes)

1. claude.ai → Projects → **+ Create Project**
2. Name it: **"Sherlock — Deutsche Adaption"**
3. **Set Custom Instructions** → paste ALL of
   `DE-CLAUDE-PROJECT-INSTRUCTIONS.md`. Save.
4. **Project Knowledge → Add Content** → upload the 4 DE files.
5. Done.

## ▶️ Per-episode usage (identical to the French workflow)

1. **FRESH chat** → paste the **final polished English script**.
2. Claude replies: one-line part plan + **PART 1** (pure German between
   copy-markers).
3. **"next"** → next part. Final part comes with **3–4 TITEL + BESCHREIBUNG
   + 10–12 TAGS + 1 QUIZ**, each with a one-line English gloss.

## ⚠️ One-time calibration (Episode 1 — do not skip)

Send ~1,500 words of the German output to a **native German reviewer**
(Fiverr, $20–50): *"Does this read like it was originally written in German,
in the register of a classic Sherlock Holmes translation? Flag any
unnatural phrasing, Anglicisms, or wrong register."* Feed corrections back →
codify as new rules in the DE files. The French project needed exactly one
such round; expect the same here.

## 📏 Part math

German word count runs ≈ **0.95–1.05×** English (compound words compress),
but speaking time runs slightly longer. Parts stay at **3,500–4,500 German
words**, cut only at chapter boundaries — part counts will mirror the
English structure almost one-to-one.

## 🔒 The three German-specific guarantees

1. **Präteritum narration, Perfekt only in dialogue** — the single loudest
   amateur-tell in German is Perfekt narration. Hard-enforced.
2. **Names never translate; genitives never take the Deppenapostroph**
   (Watsons Stuhl, Holmes' Methode — never "Watson's").
3. **The Bell → „Die Glocke"**, and Holmes files the card under the letter
   **G** — the index letter follows the German name (same logic as the
   French B→C).
