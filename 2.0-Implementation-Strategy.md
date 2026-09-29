Treat the combined P1-01 through P1-07 ticket as the core workout usability release. Organize the remaining work into smaller tickets around shared data changes and dependencies.

The main design rule should be: templates describe what you intend to do; sessions preserve what you actually did. Updating a reusable workout, exercise, or equipment setup should not silently change historical records.

Order | Ticket | Backlog items | Implementation strategy
-- | -- | -- | --
1 | Define the workout data model and terminology | P1-11, P1-12, P2-01, P3-09 | Document Exercise → Workout → Plan → Session, ownership of each field, and planned versus performed values. Produce the ERD, table inventory, field dictionary, and initial C4 diagrams. Confirm the essential logging and reporting needs. This can happen while the combined usability ticket is underway.
2 | Add reusable gym and equipment setups | P1-08, P2-09 | Introduce selectable equipment and gym records, plus named setups containing position values. Allow saving a setup against an exercise or workout. Copy the selected setup into a session so later template changes do not alter its history.
3 | Add workout reuse and template updates | P1-09, P2-02, P2-06 | Build shared copy/update operations for Set Groups, saving live changes to a template, saving a new workout, and rerunning history. Preserve a link to the source template while keeping performed session data separate.
4 | Add notes, strategy, and session focus | P1-10, P2-10, P2-12 | Define separate ownership for workout strategy, plan strategy, session focus, and closing notes. Add tagging after those note types are established. Introduce #nextworkout reminders with an explicit way to acknowledge or carry them forward.
5 | Extend exercise timing and session phases | P2-03, P2-04, P2-05 | Add duration-based sets, movement-phase timers, and exercise setup time through one coordinated timing design. Preserve the existing final workout cool-down as a separate phase. Share timer logic with Armory where useful.
6 | Add exercise catalog maintenance and improve list performance | P2-07, P2-08, P2-14 | Implement archive/Trash/Restore, stable catalog identifiers, and versioned default-catalog restoration. Preserve custom exercises and historical references. Improve loading, filtering, and selection behavior for large lists.
7 | Add weekly and monthly plan views | P2-11 | Start by displaying the existing day-of-week assignments in calendar views. Make each occurrence open its plan. Add more advanced scheduling only when the underlying scheduling requirements are defined.
8 | Build exercise learning content and RPE guidance | P2-13, P3-02 | Use the same RPE descriptions in the selector and Armory reference page. Add a consistent structure for exercise instructions, numbered steps, and original instructional images.
9 | Add Field activity recording | P3-04, P3-05 | Establish activity records for treadmill, bike, and steps, including units and data source. Start with manual recording, then add device integrations. Support linking a warm-up activity to a training session.
10 | Add catalog review and bulk editing tools | P3-03, P3-08 | Build custom-equipment review and the spreadsheet-style exercise editor around the same validation and catalog identifiers used by Android. Define the supported import/export or service interface before building the web editor.
11 | Add AI-assisted exercise creation | P3-01 | Add suggestions to the established exercise form. Require review before saving and map suggested muscles/equipment to the existing catalog rather than creating inconsistent duplicate labels.
12 | Define and pilot Field challenges | P3-06 | After activity recording is reliable, define passing events, scoring, eligible activities, and reward rules. Pilot Running Tag/Bike Tag before adding sponsorship administration.
13 | Add the police news feed | P3-07 | Treat this as an independent feature with defined content sources and categories for obituaries, awards, and general news.

Decisions to settle before database changes
These belong in Ticket 1 because they affect several later tickets:


Decision | Recommended starting behavior
-- | --
Applying a Set Group | Copy its prescribed sets into the workout. Later changes to the saved group do not automatically rewrite existing workouts.
Updating a template from an active workout | Explicitly choose which changes to save. Keep the performed session intact.
Rerunning history | Create a fresh session with no completed sets, actual results, or elapsed timing. Define whether its prescription uses the previous planned or performed values.
Equipment setup changes | Reusable setups remain editable; each session retains the setup recorded for that session.
Timed exercise values | Store duration separately from repetitions. Do not use the reps field to represent seconds.
Rest versus setup time | After an exercise’s last set, classify the first minute as break and subsequent time before the next exercise starts as setup. Keep final-session cool-down separate.
Deleting an exercise | Remove it from normal selection while retaining the information required by historical sessions.

Delivery approach

For each ticket, implement a complete path through database → repository → ViewModel → screen → history/reporting, rather than adding disconnected UI controls first.

Use these completion checks where applicable:
- Existing workouts and history survive the database migration.
- New values save, reload, and appear correctly in history.
- Template changes do not unexpectedly alter completed sessions.
- Pause/resume and reopening the app preserve timing and entered data.
- Relevant screens remain usable in portrait, landscape, and with the keyboard open.

The next development batch should be Tickets 1–4. They establish the data structure and deliver the highest-value remaining improvements: reusable equipment settings, easier workout reuse, and meaningful notes and training focus.