# VELVETINE
## Master Product Report | Updated 10 December 2026

**Project:** MY APP  
**Platform:** Android personal app  
**Status:** Product design and decisions record. This is not an implementation specification yet.

> **Authority:** The original `Pasted text.txt` uploaded on 9 December 2026 remains preserved as the baseline blueprint. This updated report incorporates later decisions from the project conversations. Where exact prior selections have not been recovered, they are explicitly marked as needing source verification rather than guessed.

---

## 1. Product vision

Velvetine is a personal, colourful, interactive wellness and memories app. It combines practical daily-care tracking with personalisation, themed motivation, and a digital scrapbook. It should feel warm, playful and genuinely useful, not like a generic habit tracker.

### Product principles
- Android personal-phone app; no Play Store submission is required.
- Aim for ₹0 core build and use.
- Local-first architecture. Core features should work offline.
- No mandatory account or cloud service.
- Optional backup; no continuous cloud sync.
- Privacy, reliability, data integrity and a polished experience take priority.
- No pink primary theme. Pink may appear in individual scrapbook decorations or artwork.
- Preserve finalized decisions. Do not silently redesign or remove features.
- Design before code: implementation begins only after product design and architecture are sufficiently specified.

## 2. Decision labels

- **LOCKED:** Explicitly selected or confirmed in project discussions. Preserve unless the user changes it.
- **PROPOSED:** A recommendation, not a final decision.
- **UNRESOLVED / SOURCE CHECK REQUIRED:** The detail needs discussion or recovery from the original decision message. Do not silently choose a value.

## 3. Platform and technical direction

The established technical direction is:

| Area | Direction |
|---|---|
| Android app | Flutter |
| Local database | SQLite / Drift |
| Notifications | `flutter_local_notifications` |
| Scheduling | Android AlarmManager / WorkManager where appropriate |
| Animations | Rive and Flutter animations |
| Calendar | Custom Flutter calendar |
| Theme preferences | Local preferences |
| Initial storage | Local device storage |

**Still to specify before implementation:** final database schema, notification scheduling and permission/reboot recovery architecture, detailed screen specifications, and exact backup container/file format.


### LOCKED calendar-day boundary
- The calendar-day boundary is midnight in the device's current local timezone. Activity after midnight belongs to the new calendar day.
- Reminder and waking/activity behaviour must not blindly reset or send notifications at midnight; reminder schedules follow their separately specified rules.

## 4. Navigation and app structure

### LOCKED navigation
Persistent bottom navigation with five destinations:
1. Home
2. Care
3. Calendar
4. Memories
5. More

More is a hub, not a replacement for the bottom navigation. The More hub uses the selected hybrid layout (choice C) and shortcut organisation (choice B):
- **My Space:** personal profile/basic details, personal notes and reflections, and personal milestones/app journey. It does not contain theme/appearance controls or app-management settings.
- Personalisation
- App Management

The earlier blueprint's Profile bottom tab is superseded by the five-tab structure above. Profile / App Settings remains a settings concept within the app hierarchy; its exact placement and screen naming should follow the agreed More/App Management structure, not restore Profile as a bottom tab.

### LOCKED navigation interactions
- Home floating action button: choice A, opens a bottom action sheet while Home remains visible.
- Navigation style: choice C.
- More hub layout: choice C, hybrid.
- More shortcut organisation: choice B.

### Care hub
Care contains four feature cards, each opening its own dedicated screen:
- Water
- Vitamins
- Period
- Hair Studio

## 5. Home screen

### LOCKED personality and layout
- Home personality: choice C, a functional dashboard with strong animated themed personality.
- Dashboard layout: choice C.
- Content layout: choice C, with later selections A + C and A incorporated into the final hierarchy.

### LOCKED content hierarchy
1. Date
2. Cinematic greeting
3. Daily overview
4. Fixed 2×2 feature grid
5. Expandable Quick Actions FAB

The fixed 2×2 grid contains Water, Vitamins, Period and Hair Studio. The FAB opens the bottom action sheet. Home should surface useful progress, today's tasks and contextual themed motivation without becoming overcrowded.

## 6. Care features

### 6.1 Water tracker — LOCKED core
- Custom daily target.
- Custom glass and bottle sizes.
- One-tap logging.
- Animated progress.
- Daily and historical records.
- Custom reminder intervals.
- Wake-up and sleep schedules.
- Snooze and repeat.
- Unanswered reminders repeat and gradually slow down according to the agreed reminder philosophy.
- Dismissing a notification does not count as drinking.
- Reminders stop/adjust when the user logs water as appropriate.
- Themed notification content may be used, for example a racing/pit-stop style reminder.

**Source-check required:** exact interval values, exact slowdown stages, daily cap, and precise first-unlock/active-phone-use trigger. A prior summary described a post-unlock active-use trigger, but the original selection wording has not been recovered here; do not treat its exact timing as verified.

### 6.2 Vitamin tracker — LOCKED core
- Custom night-time reminder.
- Repeat when unanswered, with the agreed gradual-slowdown reminder philosophy.
- Snooze option.
- One-tap taken confirmation.
- Calendar records taken, missed and unconfirmed separately.
- Dismissing a notification does not mark the vitamin as taken.
- Historical records can be corrected.

**Source-check required:** exact reminder times, repeat intervals, slowdown stages and daily cap.

### 6.3 Period tracker — LOCKED core
1. On the predicted date, ask whether the period has started.
2. Once marked started, check in once every day.
3. User can select **Still going** or **Period ended**.
4. When marked ended, active period notifications stop immediately.
5. Remain silent until the next predicted cycle.
6. Predictions use the user's recorded cycle history, not an assumed fixed 28-day cycle.
7. Calendar distinguishes actual recorded days, predicted days and unconfirmed information.
8. Predictions are estimates, not guarantees.
9. Never automatically mark a period as ended.
10. Unanswered reminders follow the agreed repeat-then-gradually-slow-down philosophy.

**Source-check required:** exact reminder slowdown stages, daily cap and any additional day-specific check-ins. A previous summary mentioned Day 3 and Day 4 prompts, but that exact selection has not been independently verified from the original message and must not be asserted as locked without checking.

### 6.4 Hair Studio — LOCKED feature scope
A personal haircare corner containing:

**Personal hair profile**
- Hair texture and length.
- Scalp type.
- Porosity, if known.
- Hair concerns.
- Current products and routine.

**Routine planner**
- Wash days.
- Optional oiling days.
- Detangling reminders.
- Protective hairstyles.
- Scalp-care reminders.
- Going-out mode and lazy-at-home mode.

**Product cupboard**
- Product photos.
- Product name and brand.
- Product type (shampoo, conditioner, serum, oil, mask, etc.).
- Usage frequency and notes.

**Hair food and masks**
- Food inspiration.
- Nutritional information.
- Hair mask ideas.
- Product-based alternatives.

Routines must be personalised, editable and realistic. No magical hair-growth claims or irritating DIY experiments. Haircare notifications can be controlled independently.

**UNRESOLVED:** Whether routine creation is app-suggested and customised, manual, or hybrid. A hybrid was recommended, but recommendation is not a confirmed selection.

## 7. Calendar — LOCKED
One calendar connects:
- Water consumption and target.
- Vitamins taken, missed and unconfirmed.
- Period actual and predicted days.
- Haircare completed routines and tasks.

Tap any date to view its history. No fake completion records. Missing logs remain unlogged. Historical entries can be edited or corrected.

## 8. Memories — LOCKED
A full digital scrapbook, not a plain notes page.
- Multiple photos per page.
- Page title and writing.
- Drag and arrange photos.
- Resize photos.
- Stickers, doodles and washi tape.
- Colourful backgrounds and free-positioned text.
- Dates, locations, people, moods and tags.
- Edit pages later.
- Monthly memory galleries.
- Favourites.
- Multiple pages per day.
- Photo-only layouts.
- Original photos remain on the phone; backup copies are included when backup is used.
- No continuous cloud sync; optional backup only.

## 9. Themes, personalisation and motivation

### 9.1 Four theme worlds — LOCKED
1. **F1 Paddock:** papaya orange, black and racing graphics.
2. **Marvel Universe:** comic panels, bold colours and action.
3. **Scrapbook:** lavender, stickers and paper textures.
4. **Cinema Mode:** dark, cinematic and editorial.

The four-world rotation choice A is one world per day. Manual theme switching is also part of the agreed direction. The app's functionality remains the same while visual identity, animations, dialogue and action labels change. No pink primary theme.

### 9.2 Motivation is an engagement layer, NOT a separate feature department
The user clarified that “motivation” means the literal motivation to open the app and complete daily care, for example a favourite person/character appearing in a water reminder. It is not a separate bottom tab, department, standalone wall, or independent feature area.

### 9.3 Hot Men / favourite-person content — LOCKED correction
**Hot Men is theme content used by the notification and reminder experience. It is NOT a “Hot Men Wall.”**

It must not be represented as:
- A wall or gallery.
- A standalone feature or destination.
- A separate bottom-navigation tab.
- A separate screen invented for this content.

Instead, it belongs within the Theme / Personalisation content system and supplies motivating material to relevant app experiences, especially notifications and reminders.

The agreed content direction includes:
- Multiple favourite people and characters.
- Automatically rotating favourites.
- Real photographs as well as character-themed artwork.
- Content presented in the active theme's visual language.
- Contextual use in water reminders, vitamin reminders, period check-ins and other relevant reminders/interactions.
- The purpose is to make the user want to open the app and complete the action, not to create another feature to manage.

The exact rotation cadence and selection mechanics should follow the user's prior choices. The source message for the precise cadence has not been recovered in this report, so do not invent a schedule or assume “every reminder” unless verified.

### 9.4 Dialogue and quote integrity — LOCKED
- Movie, Marvel, F1 and sitcom references are welcome.
- Authentic dialogue must be accurately verified and attributed.
- Never invent a quote and attribute it to a real character or person.
- Quote metadata should include exact wording, speaker, movie/show/event, episode or scene where available, source URL and verification status.
- Original fan-style messages are allowed only when clearly labelled as original, not as authentic dialogue.
- Use appropriately short excerpts, licensed material or user-provided content rather than copying entire scripts.

### 9.5 Where controls live
- Theme selection, favourite people, photographs, character artwork and dialogue belong under **More → Personalisation / Theme**.
- Reminder schedules, notification preferences and per-category controls belong under **Profile / App Settings** within the app settings hierarchy.
- Theme content supplies the personality/material; notification settings control delivery. These are related but distinct responsibilities.

## 10. Notifications and reminder system

### LOCKED cross-cutting behaviour
- Individual controls for water, vitamins, period and haircare. One category must not silence another.
- Reminder behaviour includes repeating when unanswered and gradually slowing down, as discussed for the reminder system across relevant categories.
- Dismissing a notification is not the same as completing an activity.
- Snoozing postpones a reminder; it does not mark the activity complete.
- A logged/confirmed action should stop the relevant active reminder sequence.
- Daily notification limits/caps were discussed and selected in prior project conversations; the exact selected number is not recovered in this report and must be source-checked, not guessed.
- Notification content can use active theme material and rotating favourite-person content.
- Themed examples may use activity-appropriate language, such as an F1 pit-stop hydration reminder.

**SOURCE CHECK REQUIRED:** exact initial intervals, slowdown stages, snooze values, daily maximum per activity, quiet-hour rules and Android reboot/permission recovery behaviour. The project history confirms these were discussed; missing exact values here are retrieval gaps, not permission to invent new defaults.

Android delivery depends on platform permissions and battery restrictions. The app should be designed for reliability but must not promise 100% delivery under all device conditions.

## 11. Backup, restore, merge and deletion

### Recovered backup direction
- Full backup approach.
- Original media remains on the phone; optional backup copies are included.
- No continuous sync.
- Automatic and manual backup.
- Automatic backup every 7 days, only if data changed.
- Wi-Fi only.
- First eligible opportunity after the seven-day threshold; retry later if unavailable.
- Automatic backup can be adjusted or disabled.
- Manual **Backup Now** remains available.
- Google Drive is optional; private app-data destination (`appDataFolder`) was selected.
- No additional app-level encryption was selected in the earlier recovered summary (choice D).
- Keep the latest four automatic backups.
- Successful automatic backup: quiet status notification.
- Successful manual backup: in-app confirmation.
- Failure: notify the user.

### Restore and merge
- Restore any verified backup among the retained backups.
- Preview backup date/time, size and contents before restore.
- On restore conflict, ask every time: Replace, Merge or Cancel (choice C).
- Smart Merge selected (choice C).
- Detect exact and similar duplicates; warn/suggest rather than silently remove.
- Never automatically delete data or photos during merge. User chooses cleanup.
- Backup should represent a consistent snapshot. Changes made while backup runs are picked up in the next backup.

### Deletion / Recently Deleted
- Recently Deleted retention: 30 days.
- Recently Deleted items are excluded from future backups.
- Older backups remain unchanged.
- Before permanent deletion, warn that existing backups may still contain the deleted items; user can cancel or continue.
- Do not silently rewrite older backups to erase their historical contents.

**SOURCE CHECK REQUIRED:** exact backup file/container format; exact manual-backup deletion policy; precise deletion scope; field-level Smart Merge conflict rules; and any additional file export/import format choices. The user explicitly confirmed these were discussed, so these are recovery gaps, not newly open product decisions. Do not invent ZIP, JSON or another format.

## 12. Privacy, onboarding and quality requirements

- Onboarding for targets, schedules, preferences, favourites and personal profiles.
- Local-first operation and offline access for core functions.
- Optional cloud backup; no mandatory account.
- App lock / biometric protection, especially for period data and private photos.
- Export, backup and restore safeguards.
- Correctable historical records.
- Achievements, collectible stickers and celebratory animations without guilt-tripping.
- Accessibility: readable text, adjustable notification sounds, adequate contrast and reduced-motion option.
- Internet may be needed for quote verification and optional backup, but core tracking should remain usable offline.

## 13. Current decision register

### LOCKED
- Product name: Velvetine (replaces The Daily Dose as the current product name).
- Calendar-day boundary: midnight in the device local timezone.
- My Space: personal-world area for profile/basic details, notes/reflections and milestones/app journey; separate from Personalisation and App Management.
- Personal Android app; local-first and offline core.
- Flutter + SQLite/Drift technical direction.
- Five bottom tabs: Home, Care, Calendar, Memories, More.
- Home FAB opens bottom action sheet; selected navigation and More hub layouts.
- Home hierarchy and four-card Care grid.
- Water, vitamin, period, Hair Studio, Calendar and scrapbook feature scopes described above.
- Four theme worlds and daily theme rotation direction, with manual switching.
- Motivation is an engagement layer, not a separate department.
- Hot Men/favourite-person content is theme material for notifications/reminders, not a wall/gallery/screen.
- Multiple favourites, rotating content, real photos and character artwork.
- Verified dialogue attribution; no fabricated quotations.
- Notification controls by category; repeat/gradual slowdown philosophy; dismiss is not completion.
- Recovered backup cadence, retention and restore/merge choices listed above.

### PROPOSED / RECOMMENDED, NOT LOCKED
- Hybrid Hair Studio routine creation (app suggestion that user customises).
- Specific detailed database and notification implementation choices beyond the established technology direction.

### UNRESOLVED OR SOURCE CHECK REQUIRED
- Hair routine creation mode.
- Exact reminder intervals, slowdown stages, snooze values and daily cap.
- Exact water first-unlock trigger details.
- Exact period day-specific prompts.
- Exact favourite rotation cadence.
- Exact backup file/container format and detailed deletion/merge rules.
- Final database schema, permission/reboot recovery design and detailed screen-by-screen UI specifications.

---

## 14. Non-negotiable continuity note

Do not reintroduce a “Hot Men Wall.” Do not turn motivation into a separate department or navigation destination. Favourite-person photographs, character artwork and verified dialogue are theme content that can appear contextually in notifications, reminders and related app interactions. Keep theme content and notification delivery settings conceptually separate: Personalisation owns the content; App Settings owns when and how reminders are delivered.

**This report supplements the original `Pasted text.txt`; it does not replace or erase the original source blueprint. The product was renamed Velvetine on 10 December 2026; earlier references to The Daily Dose are historical.**
