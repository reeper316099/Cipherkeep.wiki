# Study Engine Service

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/STUDY_ENGINE.md](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/docs/STUDY_ENGINE.md)
- [packages/server/src/study.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/server/src/study.ts)
- [packages/shared/src/study/skills.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/study/skills.ts)
- [packages/shared/src/study/stats.ts](https://github.com/reeper316099/Cipherkeeep/blob/9bbca00e/packages/shared/src/study/stats.ts)

</details>



## Purpose and Scope

The Study Engine Service (`StudyService`) manages spaced repetition scheduling (SRS), skill domain evaluation, retention metrics, and study activity logging for Cipherkeep. Operating entirely locally through the server component (`@cipherkeep/server`), it processes user card ratings using an SM-2 variant algorithm, tracks daily study quotas, aggregates skills map scores across customized security domains, and calculates learner threat levels to encourage consistent review habits.

Sources: `packages/server/src/study.ts:1-278`, `docs/STUDY_ENGINE.md:1-35`

---

## 1. Core Architecture and Dependencies

The service is instantiated with `StudyDeps`, which binds the JSON storage engine (`JsonStore`), entity repositories (`Repo`), activity log (`ActivityLog`), and configuration settings (`Settings`) [packages/server/src/study.ts:50-55]. 

SRS state is persisted inside `study/srs-state.json`, validated at runtime via `StateSchema` [packages/server/src/study.ts:26-40, 72-78]. Each item records ease factors, interval lengths, due dates, repetition counts, lapses, and initial review dates (`firstAt`) to govern daily new-card limits.

```mermaid
graph TD
    sub0["Natural Language Space"]
    sub1["Code Entity Space"]

    sub0 --- sub1
    ClientRequests["HTTP Client Request"] --> StudyServiceAPI["StudyService.queue() & .answer()"]
    StudyServiceAPI --> StateStorage["JsonFile<StateFile> at study/srs-state.json"]
    StudyServiceAPI --> Repositories["Record<CollectionName, Repo> (Commands & Concepts)"]
    StudyServiceAPI --> ActivityLog["ActivityLog.record()"]
    
    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 1: Study Service Architecture bridging request intake to state storage and repositories.*

Sources: `packages/server/src/study.ts:26-79`

---

## 2. Spaced Repetition Scheduling and Queue Generation

The study queue compiles due reviews and limited fresh cards based on daily quotas [packages/server/src/study.ts:93-131]. 

### Queue Construction Logic
1. **Quota Calculation**: Determines how many new cards can be introduced today by counting items with a `firstAt` timestamp matching the current timezone-adjusted day key, subtracted from `studyNewPerDay` [packages/server/src/study.ts:106-110].
2. **Due Item Collection**: Scans unarchived commands and concepts. If an item has past review history (`lastAt`), it checks if the card is due using `isDue()` [packages/server/src/study.ts:114-123].
3. **Fresh Item Collection**: Unpracticed items are gathered as fresh cards and capped by the available new-card quota [packages/server/src/study.ts:124-129].
4. **Ordering**: Due items are ordered by due date; fresh items are sorted alphabetically by card title [packages/server/src/study.ts:127-128].

When a user submits a card rating via `answer()`, the service computes the next scheduling state using `schedule()` from `@cipherkeep/shared`, updates `study/srs-state.json`, and patches the corresponding command or concept repository record with the updated mastery score and practice timestamps [packages/server/src/study.ts:133-175].

Sources: `packages/server/src/study.ts:85-175`, `docs/STUDY_ENGINE.md:5-18`

---

## 3. Skills Map and Domain Scoring

The skills map evaluates learner progress across security domains defined in `DEFAULT_SKILL_DOMAINS` (e.g., Linux, Bash, Web Security, Cryptography) [packages/shared/src/study/skills.ts:1-26]. 

Each domain score (0–100) is aggregated from four weighted components using `scoreDomains()` [packages/shared/src/study/skills.ts:79-151]:
- **Concepts ($\le 35$ points)**: Evaluates difficulty-weighted confidence ratings, saturating at 6 points [packages/shared/src/study/skills.ts:74, 110-115].
- **Commands ($\le 25$ points)**: Sums command masteries divided by 3, saturating at 10 points [packages/shared/src/study/skills.ts:75, 116-121].
- **Labs ($\le 30$ points)**: Counts completed lab difficulties (Easy=1, Medium=2, Hard=3), saturating at 8 points [packages/shared/src/study/skills.ts:61, 76, 122-130].
- **Recency ($\le 10$ points)**: Applies an exponential decay formula based on days since last activity within the domain: $10 \times e^{-\frac{\text{days}}{30}}$ [packages/shared/src/study/skills.ts:77, 131-137].

```mermaid
graph TD
    sub0["Natural Language Space: Domain Evaluation"]
    sub1["Code Entity Space: Skill Functions"]

    sub0 --- sub1
    ConceptsInput["Concept Entities"] --> ScoreDomains["scoreDomains()"]
    CommandsInput["Command Entities"] --> ScoreDomains
    LabsInput["Lab Entities"] --> ScoreDomains
    DomainsConfig["DEFAULT_SKILL_DOMAINS & aliases"] --> DomainsFor["domainsFor()"]
    DomainsFor --> ScoreDomains
    ScoreDomains --> DomainScores["DomainScore[] (Scores & Parts)"]

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 2: Skills Map scoring pipeline transforming raw entity collections into weighted domain metrics.*

Sources: `packages/shared/src/study/skills.ts:1-151`, `docs/STUDY_ENGINE.md:24-26`

---

## 4. Threat Level and Statistics

To maintain engagement, the engine calculates a learner "threat level" (`LOW`, `MODERATE`, `ELEVATED`, `HIGH`) representing study staleness [packages/shared/src/study/stats.ts:1-54]. 

### Threat Score Formula
$$\text{score} = 10 \times \text{daysSinceActivity} + 2 \times \min(\text{overdue}, 20) - 3 \times \min(\text{streak}, 14)$$

- **Defaults**: A populated profile with no activity defaults to 3 idle days (MODERATE nudge); an entirely empty profile yields score 0 (`LOW`) [packages/shared/src/study/stats.ts:24-35].
- **Streaks**: Calculated via `computeStreak()`, tracking consecutive active days ending today or yesterday [packages/shared/src/study/stats.ts:77-97].
- **Weekly Aggregation**: `weeklyMinutes()` accumulates practice durations into Monday-based weekly slots for historical charting [packages/shared/src/study/stats.ts:99-122].

Sources: `packages/shared/src/study/stats.ts:1-122`, `docs/STUDY_ENGINE.md:28-34`

---

## 5. Session Logging and Persistence

Each study rating appends a JSON record to monthly JSONL session logs located at `study/sessions/YYYY-MM.jsonl` [packages/server/src/study.ts:177-184]. 

- **Thread Safety**: File writes are serialized using key-based mutexes (`this.d.store.mutex.run`) to prevent concurrency collisions when multiple study actions occur simultaneously [packages/server/src/study.ts:179-183].
- **Activity Hooks**: Successful answers trigger an activity log entry via `ActivityLog.record()` to track daily participation streaks [packages/server/src/study.ts:171-173].

Sources: `packages/server/src/study.ts:177-184`

---
*This page was generated with [DeepWiki](https://deepwiki.com/reeper316099/Cipherkeep) from commit [`9bbca00e`](https://github.com/reeper316099/Cipherkeeep/commit/9bbca00e) and may lag behind the code. The source files in the repository are authoritative.*
