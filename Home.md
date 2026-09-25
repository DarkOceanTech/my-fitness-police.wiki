Welcome to the my-fitness-police wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | App area | Task and completion criteria
-- | -- | --
P1-01 | Active Workout / Reports | Correct the selected exercise without losing data. Replace an incorrectly selected exercise while preserving sets, weights, reps, RPE, notes, and timing.
P1-02 | Academy → Plans | Prevent overlapping workouts. Disable Start training while a session is active and provide a way to return to that session.
P1-03 | App-wide | Add quick access to the active workout. Make the current session reachable from every main tab, including when paused.
P1-04 | Academy → Add Exercise | Add multiple exercises in one selection. Refine the full-screen picker with checkboxes, a selection count, and one Add button. Return to the workout only after confirmation.
P1-05 | Academy → Edit Workout | Allow deleting individual sets. Remove a planned set and renumber the remaining sets correctly.
P1-06 | Set Details | Allow editing set type. Save warm-up/working-set corrections from active and historical set details. Standardize the label to Warm-up throughout the app.
P1-07 | Active Workout / Set Details | Improve the RPE selector. Display the rating number and its description in two columns; keep RPE optional and persist the selected value.
P1-08 | Equipment setup | Save reusable equipment settings. Support gym location, equipment make/model, and position settings, with an explicit choice of where to save them: exercise template or workout template.
P1-09 | Active Workout | Save live changes back to a template. Offer Update template and Save as new workout, while preserving the performed session’s record.
P1-10 | Active Workout / Reports | Add workout and end-of-session notes. Store notes against the correct workout/session and make them available in history.
P1-11 | Data documentation | Document the current capture model. Produce an ERD, table inventory, and field dictionary covering units, relationships, planned versus actual values, and active/break/setup timing.
P1-12 | User research / Dispatch / Reports | Identify the essential data and displays. Confirm what lifters need to enter during a workout and what they need to review afterward; use this to guide subsequent fields and charts.

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | App area | Task and completion criteria
-- | -- | --
P2-01 | Academy | Review Exercise → Workout → Plan. Define each item’s purpose, what it owns, and how changes propagate before expanding template behavior.
P2-02 | Academy → Exercises / Templates | Save reusable Set Groups. Save, name, and apply a group of prescribed sets without re-entering every row.
P2-03 | Active Workout | Separate exercise recovery from setup time. After an exercise’s last set, record a one-minute break; classify additional time before the next exercise starts as that next exercise’s setup time. Keep this distinct from the final workout cool-down.
P2-04 | Academy / Active Workout | Support duration-based exercises. Allow exercises such as planks to record planned and actual duration instead of requiring a rep count.
P2-05 | Active Workout / Armory → Timer | Support movement-phase timing. Configure hold and execution durations, such as two seconds holding and one second moving. Decide which timer functionality can be shared with Armory.
P2-06 | Reports → Workout History | Rerun a recorded workout. Create a fresh session from a historical workout without copying its completion status or elapsed times.
P2-07 | Academy → Exercise library | Add exercise Trash and Restore. Archive exercises from normal selection and allow restoration without damaging historical workout references.
P2-08 | Academy → Exercise library | Restore the default catalog. Restore defaults from a designated website/GitHub source or fork while preserving custom exercises and history.
P2-09 | Academy → Exercise creation | Add an equipment dropdown. Select existing equipment or create a reusable custom entry.
P2-10 | Academy → Plans / Active Workout | Add strategy and focus. Support an overall strategy plus daily, weekly, or session focus. Use the 09/08 overhead-press notes and 09/23 bench-strength example as design cases.
P2-11 | Academy → Plans | Add weekly and monthly plan views. Show scheduled plans and provide navigation into each plan.
P2-12 | Notes | Support note tags and reminders. Recognize tags such as #nextworkout, allow filtering, and define how reminders appear in a later session.
P2-13 | Armory → Learning/training | Add RPE guidance. Explain the rating scale and link to it from RPE selectors.
P2-14 | App-wide performance | Improve long-list loading. Lazy-load exercise lists while preserving search, filters, selections, and scroll position.

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body>
ID | App area | Task and completion criteria
-- | -- | --
P3-01 | Academy → Exercise creation | Add AI-assisted exercise entry. Suggest names and anatomical target muscles for the user to review before saving.
P3-02 | Academy → Exercise information | Create original instructional images. Add consistent, step-by-step visuals to exercise information pages.
P3-03 | Administration | Review custom equipment for official use. Define approval and conversion rules so custom entries can map to official catalog entries without breaking saved setups.
P3-04 | Field / Academy warm-ups | Capture treadmill and stationary-bike activity. Record relevant activity data and support linking a bike warm-up to a training session.
P3-05 | Field | Add step tracking. Define the data source and how steps should appear alongside other activity records.
P3-06 | Field → Challenges | Explore Running Tag / Bike Tag. Define passing-based scoring, Ragnar-style “kills,” eligible sports, sponsored points, and rewards. Retain Kris Eagles as a reference.
P3-07 | Administration | Add a police news feed. Organize obituaries, awards, and general police news.
P3-08 | Web companion | Create a spreadsheet-style exercise editor. Support editing the exercise catalog’s full set of fields.
P3-09 | Architecture documentation | Create C4 diagrams. Document the system context, Android app, storage, and planned external services.

</body></html><!--EndFragment-->
</body>
</html>