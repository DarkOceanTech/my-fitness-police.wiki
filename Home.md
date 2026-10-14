# myFitness Police

**Plan your training. Log your work. Track your progress.**

**Project status:** Active development / Android prototype.

[Repository](https://github.com/DarkOceanTech/my-fitness-police) · [README](https://github.com/DarkOceanTech/my-fitness-police/blob/main/README.md) · [Project Board](https://github.com/orgs/DarkOceanTech/projects/3) · [Issues](https://github.com/DarkOceanTech/my-fitness-police/issues)

# Overview

myFitnessPolice is an Android-first strength and fitness tracking application built around reusable workouts, training plans, and detailed session recording.

The app combines a police-inspired visual theme with practical tools for preparing exercises, recording sets and results, reproducing equipment positions, and reviewing progress. Its central goal is accurate data capture during training and useful information afterward.

This wiki is the project’s documentation hub. It explains the application’s concepts, data model, implementation direction, and planned development. Use the README for installation and build instructions, the Master Backlog for task scope, and the Implementation Strategy for delivery groups and dependencies.

## Documentation Guide

Page | What you will find
-- | --
[README](https://github.com/DarkOceanTech/my-fitness-police/blob/main/README.md) | Project introduction, development requirements, Android Studio setup, build commands, tests, and repository structure.
[1.0 Master Backlog](https://github.com/DarkOceanTech/my-fitness-police/wiki/1.0-Master-Backlog) | Development phases, stable task references, implementation status, and completion criteria.
[2.0 Implementation Strategy](https://github.com/DarkOceanTech/my-fitness-police/wiki/2.0-Implementation-Strategy) | Implementation groups, ticket sequence, dependencies, and delivery expectations.
[3.0 Database](https://github.com/DarkOceanTech/my-fitness-police/wiki/3.0-Database) | Room/SQLite tables, fields, relationships, ordering, storage conventions, and migration documentation.
[4.0 Workout Architecture](https://github.com/DarkOceanTech/my-fitness-police/wiki/4.0-Workout-Architecture) | Domain terminology, data ownership, planned versus performed values, timing rules, reporting definitions, architecture diagrams, and proposed additions.

For a technical introduction, read **Workout Architecture**, then **Database**. To understand upcoming work, read **Master Backlog**, then **Implementation Strategy**.

## Application Areas

Tab | Purpose
-- | --
**Dispatch** | Launchpad calendar, scheduled training, completed plan records, and weekly/daily/monthly charts with Insights.
**Academy** | Exercise catalog, reusable workout variations, training plans, and exercise/set preparation.
**Field** | Indoor/outdoor activity features and Circuit and Time Tracking tools.
**Reports** | Workout Log, recorded session details, corrections, grouped records, and exercise session history.
**Precinct** | Support, community, and planned learning resources.

Field and Precinct contain construction screens for features that are not yet operational. Dispatch’s **HQ** settings screen is an interactive demonstration; its preferences do not yet save or apply.

## Core Concepts

Concept | Meaning | Example
-- | -- | --
**Exercise** | A catalog movement with instructions, equipment, and anatomical target muscles. | Bent-over barbell row.
**Workout** | A reusable, ordered collection of exercises and prescribed sets. | Back — Rows Only; Biceps — Light.
**Training Plan** | An ordered combination of workouts and/or individual exercises. Direct exercises have prescriptions configured within the plan. | Back — Rows Only + Biceps — Light + an abdominal exercise.
**Session** | One execution of a training arrangement, containing copied prescriptions, recorded results, notes, timing, and completion state. | A plan performed on a specific date.
**Workout Log group** | An explicit grouping of selected recorded sessions for review. Original session data remains separate. | Separately recorded back, biceps, and abdominal sessions grouped under one plan title.

**Templates describe intended training; sessions preserve what actually happened.**

Starting training creates separate session records. Later template changes must not silently rewrite completed sessions. Explicit corrections to recorded results remain supported.

## Typical Training Workflow

1. **Browse exercises.**  
   Open Academy to search or filter the catalog. Create an exercise when the movement you need is missing.

2. **Prepare reusable workouts.**  
   Add exercises, configure planned sets, weight, reps, set types, and modifiers, and save the workout. Add preparation notes and equipment positions where useful.

3. **Build a training plan.**  
   Include saved workouts and/or individual exercises, arrange their order, and configure direct-exercise prescriptions.

4. **Schedule training when needed.**  
   Use **Schedule training** to select calendar dates. Scheduled plans appear in the Dispatch Launchpad.

5. **Start the session.**  
   Select **Start training!**, then press **Start** on the next available set. A countdown precedes the active timer.

6. **Record each result.**  
   Press **Done** after performing the set and enter actual reps, with optional RPE and notes. Break timing continues while the result form is open. Pause the session when interrupted.

7. **Review the completed training.**  
   Use the workout summary, Reports → Workout Log, and Dispatch charts to review results and make supported corrections.

## Current Development Capabilities

- Exercise creation/editing, anatomical muscle filters, and multiple-exercise selection.
- Reusable workouts with planned set editing, copying, deletion, and drag-and-drop ordering.
- Training plans combining workouts and individual exercises, plus explicit calendar scheduling.
- Planned weight/reps, actual reps, Warm-up/Working set classification, modifiers, optional RPE, and notes.
- Persisted session state, active/rest timing, pause/resume, current-session access, and final cool-down handling.
- Equipment position capture and full-screen exercise information.
- Last-session previews and prescription imports with overwrite confirmation.
- Exercise swapping before an exercise starts.
- Workout Log filters, recorded-data corrections, and explicit grouping of selected sessions.
- Exercise session history and charts derived from local training data.

Some broader capabilities remain incomplete even where supporting controls or database fields already exist. The Master Backlog records that remaining scope.

## Technology and Data

Area | Current approach
-- | --
Platform | Android, developed in Android Studio.
Language | Kotlin.
Interface | Jetpack Compose and Material 3.
State | ViewModels and Kotlin Flow.
Persistence | Room over local SQLite.
Application flow | Database → Repository → ViewModel → Screen → History/Reporting.
Testing | Local unit tests, Android instrumentation, and Compose UI tests.

The app currently stores its operational training data locally. Azure Table Storage is a planned direction; Azure SQL is being considered for future analytics. Cloud synchronization is not currently implemented.

Weights are stored in integer grams and displayed as pounds. Timestamps and elapsed durations have distinct meanings. Metric definitions, historical fallbacks, and proposed changes are documented in Workout Architecture.

Database changes must preserve existing recorded training through explicit migrations. Exported Room schemas and application source define the implemented structure; technical documentation should be updated alongside schema changes.

## Development Roadmap

The **P** in task references means **Phase**. A reference such as `P1-08` identifies Phase 1, task 08.

Phase | Focus
-- | --
**P1** | Core logging, usability, data integrity, equipment reuse, template updates, notes, and model documentation.
**P2** | Workout preparation, reusable Set Groups, timing extensions, historical reuse, catalog maintenance, scheduling views, and guidance.
**P3** | Activity recording, instructional content, assisted entry, administration, community features, and companion tools.

Implementation groups organize related tasks by shared dependencies and delivery goals. They may include references from more than one phase.

Status | Meaning
-- | --
**Closed** | The listed implementation scope is complete.
**Open** | Work remains, including partially implemented features.

Implementation completion and release verification are tracked separately. Relevant migrations, persistence, timing, navigation, and device layouts still require validation.

See the [Master Backlog](https://github.com/DarkOceanTech/my-fitness-police/wiki/1.0-Master-Backlog) for detailed scope and the [Implementation Strategy](https://github.com/DarkOceanTech/my-fitness-police/wiki/2.0-Implementation-Strategy) for delivery planning.

## Feedback and Participation

Bug reports and feature suggestions are welcome. Check the existing issues and Master Backlog before creating a new request.

For a **bug report**, include:

- The affected app area and steps to reproduce.
- Expected and actual behavior.
- Device, Android version, and app version when available.
- Screen orientation and relevant screenshots.
- Whether saved workout data or session timing was affected.

For a **feature suggestion**, describe the need, a practical training example, and the affected workflow. Include an existing phase/task reference when applicable.

[Report a bug or suggest a feature](https://github.com/DarkOceanTech/my-fitness-police/issues) · [View the project board](https://github.com/orgs/DarkOceanTech/projects/3)

## Documentation Maintenance

Keep implemented behavior, confirmed design decisions, and proposed features clearly distinguished.

When a change affects persistence, ownership, timing, or reporting, update the relevant documentation alongside the implementation. Preserve stable task references across the wiki, issues, and delivery records, and record validation results and remaining limitations with completed work.

