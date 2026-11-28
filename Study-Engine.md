# Study Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/go-migration/phase-0-baseline-and-scaffold.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-0-baseline-and-scaffold.md)
- [docs/go-migration/phase-1-storage-engine.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-1-storage-engine.md)
- [docs/go-migration/phase-2-domain-search-study.md](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md)
- [packages/shared/test/study.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts)

</details>



## Purpose and Scope

The Study Engine ([go/internal/study](https://github.com/reeper316099/Cipherkeep/blob/main/go/internal/study)) manages spaced repetition scheduling (using an SM-2 variant), card building, typed-answer checking, skills map evaluation, threat levels, streaks, and recommendations for Cipherkeep [docs/go-migration/phase-2-domain-search-study.md:13-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L13-L23). It runs natively in the Go backend, maintaining architectural parity with shared TypeScript study logic (`packages/shared/src/study/...`) and ensuring deterministic scheduling, local-first persistence, and robust SRS analytics [docs/go-migration/phase-2-domain-search-study.md:40-55](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L40-L55).

Sources: [docs/go-migration/phase-2-domain-search-study.md:1-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L1-L23), [packages/shared/test/study.test.ts:1-175](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L1-L175)

---

## 1. Core Architecture and Domain Model

The study engine processes command and concept entities, tracking repetition state, review intervals, ease factors, and mastery levels. Sharded storage and domain mappings coordinate card generation and spaced repetition intervals.

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]

    sub0 --- sub1
    UserReview["User Review Action"] --> StudyService["go/internal/study.Service"]
    StudyService --> SM2["SM-2 SRS Scheduler"]
    StudyService --> CardBuilder["Command and Concept Card Builder"]
    StudyService --> Repositories["Repository Shards (Commands & Concepts)"]

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 1: Study engine service request flow bridging user review actions to Go domain repositories.*

Sources: [docs/go-migration/phase-2-domain-search-study.md:13-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L13-L23), [packages/shared/test/study.test.ts:33-81](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L33-L81)

---

## 2. Spaced Repetition Scheduling and Queue Generation

The scheduling logic implements an SM-2 variant algorithm that calculates review intervals, ease factors, repetition counts, and lapses.

### Scheduler Rules and Parity
- **SM-2 Progression**: Successful reviews ("good") scale intervals following the sequence 1 day $\to$ 6 days $\to$ interval $\times$ ease factor [packages/shared/test/study.test.ts:33-44](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L33-L44).
- **Lapses**: An "again" rating resets repetitions to 0, increments lapses, resets interval to 0 (scheduled within minutes), and reduces the ease factor [packages/shared/test/study.test.ts:45-52](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L45-L52).
- **Ease Bounds**: Ease factors are bounded within $[1.3, 3.0]$ [packages/shared/test/study.test.ts:53-65](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L53-L65).
- **Queue Generation**: Quotas count new cards introduced today (`firstAt` timestamp), collect due items using `isDue()`, and assemble fresh items capped by daily limits [docs/go-migration/phase-2-domain-search-study.md:13-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L13-L23).

```mermaid
graph TD
    sub0["Natural Language Space: SRS Review"]
    sub1["Code Entity Space: schedule()"]

    sub0 --- sub1
    ReviewRating["Review Rating (again/hard/good/easy)"] --> ScheduleFunc["schedule()"]
    ScheduleFunc --> NewInterval["IntervalDays & DueAt"]
    ScheduleFunc --> NewEase["Ease & Lapses Count"]

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 2: SM-2 scheduling transformation pipeline.*

Sources: [docs/go-migration/phase-2-domain-search-study.md:13-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L13-L23), [packages/shared/test/study.test.ts:33-81](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L33-L81)

---

## 3. Typed Answer Checking and Card Building

The study engine supports interactive command and concept cards, including reveal, task, flag, and fill-in-the-blank variants.

### Answer Checking Mechanics
- **Command Normalization**: `commandsMatch()` ignores whitespace, flag clustering and reordering, leading `$` symbols, and backticks [packages/shared/test/study.test.ts:83-97](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L83-L97).
- **Tokenization**: `tokenizeCommand()` correctly extracts arguments and quoted strings [packages/shared/test/study.test.ts:98-104](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L98-L104).
- **Fill-in-the-Blank**: Deterministically selects a single token in a command example to blank out without generating unanswerable cards [docs/go-migration/phase-2-domain-search-study.md:56-65](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L56-L65), [packages/shared/test/study.test.ts:155-163](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L155-L163).

Sources: [docs/go-migration/phase-2-domain-search-study.md:56-65](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L56-L65), [packages/shared/test/study.test.ts:83-175](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L83-L175)

---

## 4. Skills Map, Threat Level, and Statistics

The study engine computes overarching metrics to evaluate learner progress, threat level, and study streaks.

- **Skills Map**: Evaluates security domains by weighting concepts, commands, labs, and recency decay [docs/go-migration/phase-2-domain-search-study.md:13-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L13-L23).
- **Threat Level**: Aggregates staleness, overdue reviews, and streak counts into a threat score (`LOW`, `MODERATE`, `ELEVATED`, `HIGH`) [docs/go-migration/phase-2-domain-search-study.md:13-23](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L13-L23).
- **Parity & Validation**: The Go implementation is validated against TypeScript parity fixtures ([fixtures/compat/parity](https://github.com/reeper316099/Cipherkeep/blob/main/fixtures/compat/parity)) ensuring exact score matching across engines [docs/go-migration/phase-2-domain-search-study.md:40-55](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L40-L55).

Sources: [docs/go-migration/phase-2-domain-search-study.md:40-55](https://github.com/reeper316099/Cipherkeep/blob/main/docs/go-migration/phase-2-domain-search-study.md#L40-L55)

---
