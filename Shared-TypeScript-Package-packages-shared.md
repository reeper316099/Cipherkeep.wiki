# Shared TypeScript Package (packages/shared)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/shared/test/study.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts)

</details>



The [packages/shared](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared) workspace provides isomorphic TypeScript utilities, schemas, constants, sanitization logic, wikilink parsers, question parsers, and study helpers (including the SM-2 spaced repetition scheduler and command-matching engine). It is consumed directly by the React frontend ([apps/web](https://github.com/reeper316099/Cipherkeep/blob/main/apps/web)), the contract and unit test suites ([packages/shared/test/study.test.ts](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts)), and can be integrated into build pipelines.

Sources: [packages/shared/test/study.test.ts:1-175](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L1-L175)

---

## 1. Study Engine & SM-2 Spaced Repetition

The study engine implements a SuperMemo 2 (SM-2) algorithm variant designed for cybersecurity concepts and command recall [packages/shared/test/study.test.ts:33-81](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L33-L81). It tracks repetition counts, lapses, interval days, and ease factors.

### SM-2 Scheduler Mechanics

*   **Initial State (`newSrs`)**: Establishes baseline SRS metadata with a default ease factor (typically 2.5) and zero repetitions [packages/shared/test/study.test.ts:35](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L35), [packages/shared/test/study.test.ts:48](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L48).
*   **Graduation & Scaling (`schedule`)**: Evaluates review ratings (`'again'`, `'hard'`, `'good'`, `'easy'`). A `'good'` rating on a new card advances the interval from 1 day to 6 days, then scales subsequent intervals by the current ease factor [packages/shared/test/study.test.ts:34-44](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L34-L44).
*   **Lapses (`again`)**: Resets repetition count to `0`, increments `lapses`, sets interval to `0` (or short minutes-based retry), and penalizes the ease factor [packages/shared/test/study.test.ts:45-52](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L45-L52).
*   **Mastery Conversion (`masteryFromSrs`)**: Maps interval tiers to integer mastery levels (e.g., 0 for new, 1 for 1-day interval, 2 for 6-day interval, 3 for 21+ days) [packages/shared/test/study.test.ts:75-80](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L75-L80).

```mermaid
graph TD
    sub5["Natural Language Space: SRS Review Evaluation"]
    sub6["Code Entity Space: schedule() and masteryFromSrs()"]

    Input["Review Rating (again, hard, good, easy)"] --> Func["schedule(s: SRS, rating, now: Date)"]
    Func --> CheckRating{"Rating Type"}
    
    CheckRating -->|"again"| Lapse["Reset reps=0, lapses++, ease -= penalty, interval=0"]
    CheckRating -->|"good/hard/easy"| Grad["Update interval = prev * ease, reps++, adjust ease"]
    
    Lapse --> Result["New SRS Object (dueAt, intervalDays, ease)"]
    Grad --> Result
    
    Result --> Mastery["masteryFromSrs(s: SRS) -> number (0-3)"]

    style Input fill:none,stroke:#000,stroke-width:1px
    style Func fill:none,stroke:#000,stroke-width:1px
    style Result fill:none,stroke:#000,stroke-width:1px
    style Mastery fill:none,stroke:#000,stroke-width:1px
```
Sources: [packages/shared/test/study.test.ts:33-81](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L33-L81)

---

## 2. Command Matching & Answer Validation

To support interactive command-line exercises and labs, [packages/shared](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared) implements robust command-line tokenization and semantic matching.

### Tokenization & Normalization (`commandsMatch`, `tokenizeCommand`)

*   **Normalization**: Strips leading shell prompt symbols (`$`), markdown backticks (`\``), and normalizes whitespace [packages/shared/test/study.test.ts:83-89](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L83-L89).
*   **Flag and Argument Handling**: Tokenizes complex commands including quoted arguments (`tokenizeCommand`) while validating option clustering and flag order independence where appropriate [packages/shared/test/study.test.ts:98-104](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L98-L104).
*   **Placeholders**: Supports placeholder syntax (e.g., `<pattern>`, `[file]`) inside expected command templates to allow flexible student answers [packages/shared/test/study.test.ts:102-104](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L102-L104).

```mermaid
graph TD
    sub7["Natural Language Space: Student Typed Answer Validation"]
    sub8["Code Entity Space: commandsMatch() & tokenizeCommand()"]

    Raw["Raw Input String: '$ ls   -a  -l ~'"] --> Norm["Strip leading $, backticks, excess whitespace"]
    Norm --> Token["tokenizeCommand(str) -> string[]"]
    Token --> Match["commandsMatch(studentInput, expectedTemplate)"]
    
    Match --> Result{"Match Correct?"}
    Result -->|"Yes"| True["Returns true"]
    Result -->|"No"| False["Returns false"]

    style Raw fill:none,stroke:#000,stroke-width:1px
    style Norm fill:none,stroke:#000,stroke-width:1px
    style Token fill:none,stroke:#000,stroke-width:1px
    style Match fill:none,stroke:#000,stroke-width:1px
```
Sources: [packages/shared/test/study.test.ts:83-114](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L83-L114)

---

## 3. Card Builders & Question Parsers

Card generation helpers transform raw domain entities (such as commands, concepts, and markdown notes) into interactive study items.

### Card Types & Generation (`buildCommandCard`, `availableCommandCards`)

*   **Reveal Cards**: Prompts user for the explanation or purpose of a command [packages/shared/test/study.test.ts:135-141](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L135-L141).
*   **Type/Task Cards**: Prompts the user to type the exact command matching a description or example [packages/shared/test/study.test.ts:142-144](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L142-L144).
*   **Flag Cards**: Tests knowledge of specific command-line flags and options [packages/shared/test/study.test.ts:145-148](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L145-L148).
*   **Fill-in-the-Blank Cards (`checkFill`)**: Deterministically blanks out a single token in an example command based on stable hashing, requiring the user to fill in the missing argument or flag [packages/shared/test/study.test.ts:149-163](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L149-L163).

Sources: [packages/shared/test/study.test.ts:116-175](https://github.com/reeper316099/Cipherkeep/blob/main/packages/shared/test/study.test.ts#L116-L175)

---
