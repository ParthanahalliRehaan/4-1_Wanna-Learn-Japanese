# Japanese Mastery 🇯🇵

A structured, progressive Japanese-learning textbook designed to take a learner from foundational Japanese to JLPT N2 proficiency.

This repository is built around one central learning principle:

**Kanji → Vocabulary (ことば) → Grammar (文法) → Sentences (文) → Comprehension → Communication**

Instead of learning kanji, vocabulary and grammar as disconnected subjects, every Dawn connects them into a practical learning system.

The objective is not simply to memorise Japanese. It is to understand how the language works, recognise its patterns, and gradually develop the ability to use it naturally.

---

## 🎯 2027 Learning Plan

The learning year is divided into two major phases.

### Phase 1: January–July

**Objective: Build a strong foundation and reach N3 readiness.**

Each Dawn introduces:

- 5 planned kanji.
- 15 new kotoba.
- 2 new grammar patterns.
- 5 minutes of speaking and listening practice with GPT.
- 2 minutes of reading practice with GPT.

An important distinction:

The 15 vocabulary words may introduce additional unfamiliar kanji that are not part of the five planned kanji.

These additional kanji are added to a Kanji Waitlist and automatically carried forward to the next Dawn's Kanji lesson.

### Phase 2: August–December

**Objective: Strengthen existing knowledge and prepare for N2.**

After the July N3 milestone, the learning system changes.

Each Dawn introduces:

- 2 planned kanji.
- 18 new kotoba.
- No new grammar patterns as a default.
- 10 minutes of speaking and listening practice with GPT.
- 10 minutes of reading practice with GPT.

Grammar will primarily be revised, reinforced and used in increasingly complex sentences.

The focus shifts towards:

- Improving kanji recognition and recall.
- Expanding vocabulary and understanding word usage.
- Reading longer and more difficult passages.
- Improving listening comprehension.
- Speaking more naturally and confidently.
- Understanding grammar in context.
- Preparing for JLPT N2 question formats.

---

## 📅 Annual Learning Targets

These are planning targets, not official JLPT-prescribed lists.

| Category | January–July | August–December |
|---|---:|---:|
| Planned kanji per Dawn | 5 | 2 |
| Kotoba per Dawn | 15 | 18 |
| New grammar per Dawn | 2 | 0 by default |
| Speaking and listening | 5 min | 10 min |
| Reading | 2 min | 10 min |

### Approximate Annual Targets

Assuming one Dawn per day:

| Category | Annual target |
|---|---:|
| Planned kanji | Approximately 1,300 |
| Kotoba | Approximately 6,000 |
| Grammar | Approximately 400 new patterns before July |

Actual progress depends on revision, retention and the number of completed Dawns.

**Important:** Introducing a kanji or grammar pattern does not mean mastering it. Every new concept must return in later revision and practical exercises.

---

## 📂 Repository Structure

```text
japanese-mastery/
│
├── README.md
│
├── 0-Foundations/
│   ├── 01-Writing-System.md
│   ├── 02-Reading-and-Writing.md
│   ├── 03-Kanji.md
│   ├── 04-Vocabulary.md
│   └── 05-Grammar.md
│
├── Kanji-Waitlist/
│   └── Waitlist.md
│
├── Dawn-0/
│   ├── Kanji.md
│   ├── Kotoba.md
│   ├── Grammar.md
│   └── Reading.md
│
├── Dawn-1/
│   ├── Kanji.md
│   ├── Kotoba.md
│   ├── Grammar.md
│   └── Reading.md
│
└── ...
```

---

## 🧠 How the Learning System Works

### 1. Kanji (漢字)

Each Dawn introduces a fixed number of planned kanji.

- January–July: 5 planned kanji.
- August–December: 2 planned kanji.

Every kanji entry must include:

1. Character.
2. Meaning.
3. On'yomi (音読み).
4. Kun'yomi (訓読み).
5. Radical (部首).
6. Radical position (部首の位置), using proper Japanese terminology where applicable.
7. Other important components (構成要素).
8. Stroke count.
9. Stroke order when useful.
10. Example vocabulary.

#### Pronunciation and Reading Examples: Mandatory Rule

Every important On'yomi and Kun'yomi reading must have its own example.

For example:

- Two important On'yomi readings = Two separate examples.
- Three important Kun'yomi readings = Three separate examples.

Every example must include:

- Japanese word.
- Hiragana reading.
- English meaning.

Example:

| Reading type | Reading | Example | Meaning |
|---|---|---|---|
| On'yomi | ニチ | 日曜日 (にちようび) | Sunday |
| On'yomi | ジツ | 平日 (へいじつ) | Weekday |
| Kun'yomi | ひ | 日 (ひ) | Sun / Day |
| Kun'yomi | か | 三日 (みっか) | Three days / Third day |

Rules:

- Never combine multiple readings into one example.
- Give every important reading its own vocabulary example.
- Prioritise common and useful readings.
- Avoid overwhelming the learner with obscure readings.
- Explain irregular readings when necessary.
- Explain how readings change depending on the vocabulary word.

#### Understanding Kanji Meaning vs Reading

- Meaning: What the kanji represents.
- Kun'yomi: Native Japanese reading.
- On'yomi: Chinese-derived reading.
- A reading is not necessarily an independent Japanese word.
- On'yomi does not necessarily have a separate English meaning.
- The meaning of a complete vocabulary word depends on the complete word, not just its individual readings.

---

### 2. Kanji Waitlist (未習漢字リスト)

**The Kanji Waitlist connects vocabulary learning to the next Dawn's Kanji lesson.**

The 15 Kotoba introduced in every Dawn may contain unfamiliar kanji.

Instead of ignoring these characters, they are collected and studied in the NEXT Dawn.

#### Waitlist Rules

1. Identify every unfamiliar kanji encountered in the current Dawn's vocabulary.
2. Check whether the kanji has already been formally studied.
3. If it has not been studied, add it to the waitlist.
4. Preserve the order of first appearance.
5. Never add duplicate kanji.
6. Carry all pending kanji into the next Dawn's Kanji lesson.
7. Remove a kanji from the waitlist once it has been formally studied.
8. If more kanji are discovered than can reasonably be studied in one Dawn, carry the remaining characters forward in their original order.
9. Previously studied kanji must never be added again.

#### Example: Dawn 1 → Dawn 2

**Dawn 1: Planned Kanji**

日・月・火・水・木

**Dawn 1: Vocabulary introduces additional kanji**

| Order | Kanji | First encountered in |
|---:|---|---|
| 1 | 花 | 花火 |
| 2 | 道 | 水道 |
| 3 | 材 | 木材 |

These three unfamiliar kanji enter the waitlist.

**Dawn 2: Kanji Lesson**

The three pending kanji are carried forward and studied alongside the next planned kanji.

The next Dawn's lesson must account for both:

- Previously discovered kanji.
- New planned kanji.

The normal daily target is five kanji, but discovered kanji must not be silently discarded to maintain that number.

If the combined workload is too large, the planned sequence can be adjusted and pending kanji can be distributed across subsequent Dawns.

#### Important

The waitlist is temporary.

It is not a separate collection of kanji to study someday. Its purpose is to ensure that unfamiliar kanji encountered during vocabulary learning are formally introduced in subsequent Dawns.

---

### 3. Vocabulary (ことば)

Vocabulary is selected according to practical usefulness, JLPT relevance and natural Japanese usage.

Daily target:

- January–July: 15 kotoba.
- August–December: 18 kotoba.

Every vocabulary entry must include:

1. Japanese spelling.
2. Reading in hiragana.
3. English meaning.
4. Kanji breakdown when applicable.
5. Word category.
6. Example sentence.

#### Vocabulary Rules

- Connect vocabulary to the planned kanji wherever possible.
- Introduce useful vocabulary even if it contains unfamiliar kanji.
- Identify unfamiliar kanji and add them to the Kanji Waitlist.
- Carry those kanji into the next Dawn.
- Never exclude useful vocabulary simply because its kanji has not been studied.
- Reuse previously learned vocabulary in future Dawns.
- Prioritise natural and commonly used Japanese words.

---

### 4. Grammar (文法)

Grammar is primarily taught through sentence patterns.

Every grammar explanation must include:

- Sentence structure.
- Meaning and usage.
- Particle explanations.
- Conjugation rules where applicable.
- Example sentences.
- Differences between similar grammar patterns.
- Common mistakes.

January–July: Approximately two new grammar patterns per Dawn.

August–December: Prioritise revision, reinforcement and practical usage.

New N2 grammar must still be introduced whenever necessary.

---

### 5. Sentences (文)

Every Dawn should connect its kanji, vocabulary and grammar through original Japanese sentences.

The learner should gradually progress from:

- Understanding individual words.
- Understanding sentence structure.
- Translating sentences.
- Constructing original sentences.
- Understanding natural Japanese expressions.

---

### 6. Reading (読解)

Reading practice is compulsory for every Dawn and must be conducted with GPT.

January–July: Approximately 2 minutes.

August–December: Approximately 10 minutes.

Practice should include:

- Reading Japanese passages.
- Reading aloud when appropriate.
- Understanding vocabulary and sentence structures.
- Answering comprehension questions.
- Revisiting previously learned material.

---

### 7. Speaking (会話)

Speaking practice is compulsory for every Dawn and must be conducted with GPT.

Practice should include:

- Answering questions in Japanese.
- Constructing original sentences.
- Holding short conversations.
- Using newly learned vocabulary and grammar.
- Practising pronunciation.
- Learning natural Japanese expressions.
- Receiving corrections and explanations.

---

### 8. Listening (聴解)

Listening practice is compulsory for every Dawn and must be conducted with GPT.

Practice should include:

- Listening to spoken Japanese.
- Understanding questions and sentences.
- Identifying familiar vocabulary and grammar.
- Responding to spoken questions.
- Understanding conversations.
- Gradually increasing listening difficulty.

---

## 🎧 Daily GPT Practice: Compulsory Rule

EVERY DAWN MUST INCLUDE:

1. Speaking Japanese.
2. Listening to Japanese.
3. Reading Japanese.

These activities are mandatory, including revision Dawns.

| Activity | January–July | August–December |
|---|---:|---:|
| Speaking and listening | 5 min | 10 min |
| Reading | 2 min | 10 min |

GPT must actively interact with the learner rather than simply provide written material.

The difficulty must gradually increase according to the learner's progress.

**No Dawn is complete without speaking, listening and reading practice.**

---

## 🔗 The Connection Between Each Dawn

Every Dawn follows this sequence:

1. Introduce planned kanji.
2. Introduce vocabulary using those kanji wherever possible.
3. Identify unfamiliar kanji in vocabulary.
4. Add unfamiliar kanji to the Kanji Waitlist in order of arrival.
5. Carry pending kanji into the NEXT Dawn's Kanji lesson.
6. Introduce or revise grammar patterns.
7. Construct sentences using learned vocabulary and grammar.
8. Complete reading practice.
9. Complete listening and speaking practice.
10. Revise previous Dawns through cumulative exercises.

New material should never exist in isolation.

Previously learned kanji, vocabulary and grammar should regularly return in later exercises.

---

## 📖 Learning Philosophy

- Understand before memorising.
- Learn through connected examples.
- Use analogies to understand difficult concepts.
- Explain grammar instead of simply giving translations.
- Explain conjugation from its underlying rules.
- Introduce common kanji readings rather than overwhelming the learner with obscure readings.
- Give an individual example for every important kanji reading.
- Distinguish textbook Japanese from natural Japanese usage.
- Never restrict useful vocabulary because of unfamiliar kanji.
- Carry vocabulary-discovered kanji into the next Dawn.
- Maintain the Kanji Waitlist in order of first appearance.
- Avoid duplicate kanji.
- Reuse old vocabulary in new sentences.
- Correct mistakes with explanations.
- Prioritise active recall over passive exposure.
- Maintain a consistent pace rather than rushing through levels.
- Revisit difficult concepts until they are understood and retained.
- Practise speaking, listening and reading every single Dawn.

---

## 📌 Dawn Completion Rules

A Dawn is considered complete only after:

- All planned and carried-forward kanji have been studied according to the session plan.
- Every important kanji reading has its own example.
- All planned vocabulary has been studied.
- Newly encountered unfamiliar kanji have been added to the waitlist.
- All planned grammar patterns have been understood.
- Sentences have been constructed using the learned material.
- Reading practice has been completed.
- Speaking practice has been completed.
- Listening practice has been completed.

**The goal is not to finish Dawns quickly. The goal is to retain what each Dawn teaches.**