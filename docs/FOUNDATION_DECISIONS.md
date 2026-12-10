# Velvetine — Foundation Decisions v1.2

**Status:** Approved baseline for starting the Flutter foundation (10 Dec 2026).
**Product name:** Velvetine.
**Authority:** `MASTER_PRODUCT_REPORT.md` wins on every product question. This note covers engineering only.
**Labels:** DECIDED = approved. DEFAULT = proposed default, owner may change. TRACKED = deliberately deferred, not forgotten.

---

## 1. Approved baseline

- Flutter + Dart, Android only.
- SQLite via Drift, **one** local database.
- Feature-based modular structure; no unnecessary layers.
- Riverpod for app state (DECIDED, subject to the compatibility check in section 4).
- go_router with a stateful shell for the locked five tabs: Home, Care, Calendar, Memories, More.
- Local-first, offline-friendly. No mandatory account, cloud service, paid service or analytics.
- Free tools and packages only. No rooting or risky phone changes.

## 2. Day-zero rules (must hold before the first table or provider exists)

| # | Rule | Status |
|---|---|---|
| 1 | **IDs:** every row uses a client-generated UUID (text primary key). No autoincrement IDs. | DECIDED |
| 2 | **Standard columns** on every user-data table: `id`, `createdAt`, `updatedAt`, `deletedAt` (nullable). `deletedAt` implements Recently Deleted (30-day retention). | DECIDED |
| 3 | **Time model:** local calendar date stored as text `YYYY-MM-DD` (`localDate`), separate from UTC instants. Never derive a day from a UTC timestamp at read time. All "now" comes from an injectable Clock service. | DECIDED |
| 3a | **Day boundary:** midnight in the device's current local timezone. Activity after midnight belongs to the new calendar day. Reminder/waking behaviour must not blindly reset or send notifications at midnight. | DECIDED |
| 4 | **Record status is explicit.** Taken / missed / unconfirmed / no-record are distinct. A missing record is never defaulted to missed or completed. System-inferred values carry provenance. | DECIDED (product-locked) |
| 5 | **Composition root:** services are built by plain Dart code (no widgets, no Riverpod). Riverpod providers wrap it. Background entry points (alarms, notification actions) call the same code. | DECIDED |
| 6 | **Migrations from version 1:** explicit `schemaVersion`, foreign keys ON, WAL mode, Drift schema dumps, and a migration test for every schema bump. Enums stored as text. | DECIDED |

## 3. Project creation checklist

- [ ] Choose a permanent `applicationId` (cannot change later without a reinstall).
- [ ] Create a **permanent signing keystore**; back it up somewhere safe (not only on this PC). Losing it means updates require uninstalling, which loses data.
- [ ] `analysis_options.yaml` with strict lints and import rules enforcing the dependency rules in `CONVENTIONS.md`.
- [ ] Free CI (GitHub Actions): `flutter analyze` + `flutter test` on every push.
- [ ] Put `MASTER_PRODUCT_REPORT.md`, this file, `CONVENTIONS.md` and the architecture blueprint in `docs/`.

## 4. Package compatibility check (do first, takes minutes)

1. Create the project, add Riverpod, Drift (+ `drift_dev`, `build_runner`), `sqlite3_flutter_libs`, go_router.
2. Confirm they resolve together, `build_runner` runs, and a trivial Drift table plus an in-memory test passes.
3. Record the exact resolved versions below, and do not upgrade major versions without approval.

Resolved versions: _(fill in after step 2)_

Riverpod codegen: **not used initially** (Drift already uses `build_runner`). Revisit only if boilerplate becomes a real problem.

## 5. Starting module layout

Create only what is needed; add folders when the first real file needs them.

```text
lib/
  main.dart
  app/            app widget, router, lifecycle
  composition/    plain-Dart service construction (database, clock, ...)
  platform/       database/, clock/  (add media/, reminders/, security/, backup/ later)
  features/       home/, care/water/, care/vitamins/, care/period/, care/hair_studio/,
                  calendar/, memories/, more/
  shared/         design components, constants
```

- `contracts/` (cross-feature read interfaces) is added when the first cross-feature read is needed (Home and Calendar).
- Each feature gets `presentation/`, `data/`, and `domain/` **only where it has real rules**.

## 6. Build order (as approved)

1. Foundation: project, theme system, shared components, five-tab shell, Home.
2. Water — **pass 1:** logging, progress, history, UI. Reminders come after the notification spike.
3. Vitamins (fixed 8:30–10:00 PM schedule — the first end-to-end notification test).
4. Period → Hair Studio → Memories → Calendar → More.
5. Test each step on the Redmi 12 5G.

## 6a. Spikes (small standalone experiments on the Redmi; each ends with a written finding)

Run the **alarm / activity-signal spike alongside the foundation**, before building Water reminders.

1. Alarm reliability (screen-off, idle, overnight, reboot, swipe-from-recents, force-stop).
2. Activity signals: Usage Access vs periodic state checks (vs a foreground service if needed); the locked fallback is "wait for next app open".
3. Background isolate reading and writing the same Drift database.
4. Lock lifecycle with Photo Picker / camera round trips.
5. Notification actions, channels, sound and image limits.
6. Load: large scrapbook page and photo-heavy PDF.

## 7. TRACKED (deferred on purpose)

- Backup: `.tdbackup` internals, Smart Merge taxonomy, Drive OAuth setup, resumable uploads.
- Backup encryption decisions (none selected in the report).
- PDF export, search (SQLite FTS5, lock-aware redaction), achievements and stickers.
- Forgotten-PIN recovery feasibility (fallback: locally generated recovery key).
- Final quote/dialogue content database (metadata fields per report section 9.4).
- Reminder arbitration implementation and every Android notification edge case.
- Performance tuning.
- Media model (copy-on-import, content-hash file names) — **must be settled before building any photo feature (Memories, favourite photos).**

## 8. Open product items (need the owner's input, not guessable)

- **RESOLVED — My Space:** a personal-world area containing profile and basic personal details, personal notes/reflections, and milestones/app journey. It does not own themes/favourites/appearance (Personalisation) or notifications/privacy/backup/security (App Management). Detailed screen layout and fields remain to be designed when the More feature is reached.
- **RESOLVED — Day boundary:** midnight local calendar-day boundary, as defined in section 2.
- Whether a manual theme switch lasts until midnight or persists.
- Period cold start: what happens with no cycle history before the first prediction.
- Notification lock-screen privacy (what text and photos show on a locked screen).
- Meaning of "snoozing respects the daily limit" given the budget has no numeric ceiling.
- Theme rotation cadence wording (report marks it to be recovered).
