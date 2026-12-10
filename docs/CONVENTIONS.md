# Velvetine — Engineering Conventions

Read this file and `docs/FOUNDATION_DECISIONS.md` at the start of every AI coding session. Read `docs/MASTER_PRODUCT_REPORT.md` before touching any feature. The report is authoritative for product behaviour. The current product name is **Velvetine**; do not introduce the retired name in new UI, package metadata, documentation or code unless preserving historical provenance.

## 1. Process rules

- Work in **small vertical slices** (one screen or one behaviour, end to end). Commit after each working slice.
- Before finishing a slice run `flutter analyze` and `flutter test`. Fix everything; do not suppress lints to get green.
- Domain logic (rules, predictions, status derivation, reminder planning) needs **unit tests in the same change**.
- **Do not add, remove or upgrade packages** without asking. Do not change architecture, folder structure or database conventions without asking.
- **Do not guess unresolved items.** If the report marks something UNRESOLVED or SOURCE CHECK, or it is listed in `FOUNDATION_DECISIONS.md` section 8, stop and ask.
- **Never remove or simplify a locked feature** to make implementation easier.
- Prefer small files and focused classes. No screens containing business logic. No duplicated rules.
- Do not create empty folders or abstractions "for later".

## 2. Dependency rules (enforced by lint where possible)

- A feature must **not import another feature**. Cross-feature reads go through interfaces in `lib/contracts/` (create it when first needed).
- `platform/` must not import `features/`.
- Domain code (pure Dart) imports no Flutter, no Drift, no Android code.
- UI never writes SQL and never schedules notifications directly. UI calls controllers, controllers call repositories/services.
- Calendar and Home are read-only consumers of other features' data.

## 3. Riverpod

- Use `Notifier` / `AsyncNotifier` and plain `Provider` / `StreamProvider` / `FutureProvider`.
- **Banned (legacy):** `StateNotifierProvider`, `ChangeNotifierProvider`, `StateProvider`. If generated code uses them, rewrite it.
- No code generation for Riverpod unless approved.
- `ref.watch` in `build`, `ref.read` in callbacks. No global mutable singletons.
- Services come from the plain-Dart **composition root** (`lib/composition/`); providers only expose them.
- Tests override providers. No test may depend on the real clock or a real database file (use the injected Clock and in-memory Drift).

## 4. Drift / database

- One database class. One `schemaVersion`. Every bump has an explicit migration step and a migration test; dump the schema with Drift's tooling.
- Primary keys are client-generated UUID text. Every user-data table has `id`, `createdAt`, `updatedAt`, `deletedAt`.
- Enable foreign keys and WAL in the database setup.
- Store enums as **text**, never as integer indexes.
- Dates: `localDate` as `YYYY-MM-DD` text; instants as UTC. Never call `DateTime.now()` outside the Clock service.
- Writes touching more than one table use a transaction.
- Soft delete via `deletedAt`; all normal queries exclude deleted rows. Permanent deletion is a separate, explicit operation.
- Missing data stays missing. Never insert fabricated "completed" or "missed" records. Status is explicit; provenance is recorded where a value is system-inferred.
- Repositories live inside their feature's `data/`. Create a repository **interface** only at real boundaries (cross-feature reads, platform services); otherwise use the concrete class.

## 5. Notifications (rules that apply from day one)

- Dismissing a notification is **never** completion. Snoozing never marks anything complete.
- Each category (Water, Vitamins, Period, Hair Studio) has independent controls; one must not silence another.
- Notification failure or denied permission must never block core tracking.
- Do not build notification scheduling logic inside screens. Reminder planning is pure Dart and testable; Android delivery is a thin adapter.
- Behaviour beyond these rules waits for the notification spikes and specification.

## 6. Locked product guardrails (quick reference — the report has the detail)

- Exactly five bottom tabs: Home, Care, Calendar, Memories, More.
- Android only. Local-first. No mandatory account, cloud service or analytics. No continuous cloud sync.
- No pink primary theme.
- Hot Men / favourite-person content is **theme content** for notifications and reminders. It is not a wall, gallery, screen or tab. Motivation is not a separate department.
- Never invent a quote and attribute it to a real person or character. Original messages must be labelled original.
- Home widgets are excluded from the initial release.
- Search has no recent-search list. Locked sections must not leak titles, previews, thumbnails or matching text.
- App lock timing and section-protection behaviour follow the report exactly.

## 7. Style

- Clear names, consistent formatting, `dart format` clean.
- Handle file and database operations safely; validate user input; handle missing permissions gracefully.
- Comments explain *why*, not *what*. Mark unresolved assumptions with `// UNRESOLVED:` and a reference to the relevant report section.
