# SQLite migrations and synchronization design

This is a **proposed Quiz Arena schema**, derived from the required features. L5 PDF pp.15–22 and E4 pp.20–32 teach the basic SQLite/model conversion methods. The multi-table migration, transactional queue and conflict details below go beyond those worked examples; see G03/G07. They are needed for the specification and should be explained before implementation.

No SQL migration or Dart implementation is written by this plan. You will write it in T19 with guidance, then inspect and test the actual schema.

## Eight required tables

Field lists are starting designs; finalize types/nullability once D01–D09 are settled. Use stable local IDs for guest and account-owned records, with a separate nullable Firebase UID mapping where needed. Never store Firebase passwords in SQLite.

| Table | Suggested fields | Keys and constraints | Main use |
| --- | --- | --- | --- |
| players | id, firebase_uid, nickname, normalized_nickname, is_guest, created_at | Primary id; nullable unique firebase_uid; local nickname constraint does not enforce cloud-global uniqueness | Profile and local participant identities |
| categories | id, name, fetched_at, offline_cycle | API category ID primary key; offline cycle counter for the proposed device/category pool | Setup dropdown and cache pool tracking |
| cached_questions | id, source_key, category_id, difficulty, encoded_source if needed, question_text, options_snapshot, correct_option_id, last_used_cycle, fetched_at | Stable primary id; category foreign key; unique source fingerprint/key after defining normalization | Offline playable immutable question content |
| question_packs | id, owner_player_id, title, version, visibility, updated_at, sync_state, cloud_id | Player FK; stable id/version policy; title nonempty | Local pack drafts and downloaded/shared packs |
| pack_questions | id, pack_id, position, question_text, options_snapshot, correct_option_id | Pack FK; unique pack+position; validate exactly four options and one correct identity | Ordered custom questions |
| matches | id, session_group_id, player_id, mode, category_id nullable, pack_id nullable, challenge_id nullable, state, rule_version, started_at, completed_at nullable, week_key nullable, score, total_questions, correct_count, duration_ms, sync_state | Player FK; stable match id; mode/state values validated; one attempt row per participant, linked by session_group_id for pass-and-play | History, rankings source and resumption policy |
| match_answers | id or composite key, match_id, question_index, question_snapshot, options_snapshot, chosen_option_id nullable, correct_option_id, outcome, elapsed_ms, awarded_points, used_lifeline | Match FK; unique match+question_index; nonnegative time; snapshot retains review data if cache/pack changes | Review and accuracy/report queries |
| pending_scores | operation_id, kind, logical_entity_id, owner_player_id, payload, revision, status, retry_count, next_attempt_at, last_error, created_at, acknowledged_at nullable | Stable operation primary key; unique kind+entity+revision where required; owner FK | Durable app-managed pending score/change queue |

`options_snapshot`/`question_snapshot` can be JSON text using the taught serialization pattern (L5 pp.11–12), with strict model validation; do not turn an unknown number of options into arbitrary widget data. Document this storage choice versus normalized option rows. Required relationships live in real key columns, not only buried inside JSON.

The name `pending_scores` is required. Proposal: support other offline modifications through a `kind` discriminator and typed payload. If you choose a clearer separate `pending_changes` support table, retain `pending_scores` as required and document the additional table. Do not use a RAM list or only the Firestore SDK cache as the durable queue.

## Identity and snapshots

- A match ID is created once and reused for history, queue and remote identity; never generate a new identity on retry.
- An option's stable identity is independent of A/B/C/D display position. Save displayed order and identity so replay/review/voice agree.
- Pass-and-play: proposal is a parent session grouping plus one `matches` row per participant. Each participant has a local `players` row. Confirm whether you need a separate sessions table for convenient group reporting; eight tables are a minimum, not a ban on necessary support tables.
- A question snapshot in a match/challenge protects old results from later pack edits or cache eviction. Challenges include the exact full question set, display mapping and rule version; saving only category or an API token is insufficient.
- Guest-to-account merge must be explicit. Keep original IDs and avoid uploading the same guest completion again with a fresh match ID.

## Migration order you will implement

1. Write the schema in `docs/schema.md` and list types, allowed nulls and deletion behavior.
2. In `migration_v1.dart`, create parent tables (`players`, `categories`, `question_packs` with its player dependency), followed by cached questions, pack questions, matches, answers and pending operations.
3. Enable/enforce relationship checks according to the chosen SQLite access setup. Do not assume merely writing a foreign-key clause makes every connection enforce it.
4. Create indexes for actual query shapes listed below. Keep migrations ordered and versioned; database creation uses the full fresh schema and upgrades apply only missing versions.
5. Test creating a new database. Seed controlled test rows and verify required constraints.
6. Test close/reopen without losing records. When a later real schema version is introduced, create a fixture database at the previous version and upgrade it while preserving rows.
7. Use an atomic transaction for each migration so a failure does not leave an apparently upgraded, partially changed schema. Never delete the user's database as your normal upgrade strategy.
8. Record schema version and observed results. Encrypted-store upgrades must be tested with the actual G02 implementation too.

The lecture's `onCreate`/version example is the foundation; multi-version data migration and atomic transaction mechanics are **Beyond the slides — G07**. Do not invent a v2 that changes nothing just to claim migration coverage.

## Query and index plan

| Screen/work | Query intent | Candidate index to justify with actual query |
| --- | --- | --- |
| Setup/offline | Eligible category+difficulty questions excluding used cycle | cached_questions(category_id, difficulty, last_used_cycle) |
| Pack editor | Questions for one pack in display order | pack_questions(pack_id, position), also unique |
| Profile history | Recent completed matches for player | matches(player_id, completed_at) |
| Review | Answers of one match in question order | unique match_answers(match_id, question_index) |
| Weekly local summary | Player/week completed scores | matches(player_id, week_key, state, score) if actual query benefits |
| Queue replay | Eligible pending state ordered by next attempt | pending_scores(status, next_attempt_at) |
| Source deduplication | Existing cached equivalent question | unique source_key after defining fingerprint policy |

Write parameterized SQL/whereArgs, limit long lists and avoid loading entire answer history for every profile render. Foreign keys and indexes have different jobs. Document why each index exists; do not index every column by habit.

## Offline question cycle

Proposed minimal policy pending D05: the device has one cycle per category. `categories.offline_cycle` identifies the current cycle; each cached question stores the last cycle in which it was used.

1. Select matching category questions not used in the current cycle; apply requested difficulty without resetting other category questions.
2. If enough eligible questions exist, choose a set and preserve order/option identities for the session.
3. Mark a question used at the agreed event (proposed: when first presented), durably and without selecting it concurrently into two active sessions. Define how cancellation/resume works.
4. Increment/reset the category cycle only after all cached questions of that category have been used. A restart does not reset usage.
5. If the selected difficulty has too few unused questions while others in the category remain, explain the shortage or offer another setup; do not silently reset the category cycle early.
6. Newly cached questions join the available pool without making previously used questions immediately eligible.

If the instructor wants per-player or per-difficulty cycles, use an explicit pool/usage support table; do not pretend the minimal device/category fields implement those additional scopes. Test every chosen scope and exhaustion edge.

## Durable finalization and replay

**Atomic local completion:** write the completed participant match, answer records and pending score operation in one SQLite transaction. A crash must not leave history saved without upload intent, or an intent referring to an unsaved result. Add pack/profile offline edits to the durable change design too.

**Replay:** load eligible pending items; send through the repository; acknowledge on success; retry transient failure using bounded/backoff scheduling. Persist attempts. Trigger synchronization at suitable app-owned events (startup, resume, network-restored signal or a successful connectivity attempt). The chosen trigger must be explained under G03; a connectivity indicator alone does not prove the server is reachable.

**Idempotency:** use the same operation/match ID remotely on every retry. A new random remote `add` document on each attempt violates duplicate protection. Lost acknowledgement means retry the same identity, not create another score. Keep an immutable per-match remote contribution or receipt so aggregate updates cannot be applied twice.

**Account changes:** process a queued record only under its owner's authenticated identity. Sign-out and sign-in as B must not upload A's pending result as B. Preserve or explicitly remove data only by the documented user policy.

## Cloud conflict contracts

| Conflict | Required invariant | Proposed implementation contract to prove |
| --- | --- | --- |
| Retried score upload | One logical result counts once | Stable match/operation document plus atomic deduplication of any aggregate contribution |
| Same challenge played again | Only first completed attempt counts | One accepted completion per challenge+player; server-enforced atomic condition, not a widget bool |
| Concurrent weekly scores | Keep best eligible score | Atomic compare/update or accepted immutable contributions with correct best projection; lower/late writes cannot overwrite best |
| Nickname race | Unique normalized nickname | Stable nickname reservation key, owner binding and atomic creation/claim |
| Offline pack edits | Chosen version policy is repeatable | Proposed owner-only versioned packs; detect stale base revision rather than silently mixing questions |
| Guest merge replay | No duplicated local/remote score | Preserve logical completion IDs through ownership transition |

Transactions, preconditions and rule-level validation require **Beyond the slides — G03**. First-completion semantics and ranking formulas are undecided, not solved by choosing a document path. “First received by Firestore” can differ from “earliest completed offline”; get D04 clarified before claiming both. Client-supplied timestamps/scores have trust limits under a client-only design; document the actual guarantees without inventing paid backend services.

## Encryption while inactive

L5 p.25 discusses secure storage for secrets; it does **not** teach encrypted SQLite. LC pp.4–9 teaches lifecycle events, not database encryption.

The required design must specify: encryption mechanism, protected key storage, encrypted data at rest, what happens to an open connection/key when inactive, safe resume/reopen and behavior during pending writes/background sync. Prefer a correctly encrypted database throughout its disk lifetime rather than a plaintext-to-encrypted toggle on each lifecycle event, if the selected extension supports the requirement. Do not choose a package or implement a key flow until explaining **Beyond the slides — G02**.

Acceptance evidence must show that the actual stored file is encrypted and cannot be read as ordinary SQLite without the proper key, that data survives inactive/resume, and that no plaintext temporary/export/cache copy defeats the requirement. This plan does not claim these checks have run.
