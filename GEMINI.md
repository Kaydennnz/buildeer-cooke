# Project Brief — Buildeer (Project 17: Workout Builder)

## App Name & Project Number
- **App Name:** Buildeer
- **Project #:** 17 — Workout Builder (`STARTER`)
- **Team Name:** *(fill in)*
- **Members:** *(fill in all 3 names)*

## The Problem
Many beginners want to start exercising but feel overwhelmed by complex routines and don't know which exercises to do, how to track their sets and reps, or how to build a realistic weekly schedule.

## Who It Is For
Beginners who want a simple, guided mobile app to learn exercises, log workouts, and get a personalized weekly plan.

## Must-Have Features
1. Profile with fitness goal, fitness level, age, and free days per week (view & edit).
2. Exercise library with step-by-step instructions.
3. Log a workout with sets and reps (create, view, edit, delete).
4. Progress chart showing workout consistency over time.
5. AI feature: generates a beginner-friendly weekly workout plan from the user's goal and free days.

## Screens
1. `LoginPage` — Email/password login with form validation.
2. `SignUpPage` — First name, middle name (optional), last name, email, password, confirm password.
3. `HomePage` — Greeting, user goal/level summary, quick-start actions.
4. `ExerciseLibraryPage` — Searchable/filterable list of exercises (with loading & empty states).
5. `ExerciseDetailPage` — Exercise instructions, target muscle, recommended sets/reps.
6. `LogWorkoutPage` — Log, edit, and delete workouts (sets, reps, date) with validation.
7. `ProgressPage` — Progress chart and workout log history.
8. `AIPlanPage` — Gemini API weekly workout plan generator with loading & error handling.
9. `ProfilePage` — View/edit profile (name, age, goal, level, free days) and Log Out.

## Firestore Collections & Fields
- **`users`**: `uid` (String), `email` (String), `display_name` (String), `first_name` (String), `middle_name` (String), `last_name` (String), `age` (Integer), `fitness_goal` (String), `fitness_level` (String), `free_days` (Integer), `created_time` (DateTime)
- **`exercises`**: `name` (String), `muscle_group` (String), `difficulty` (String), `equipment` (String), `instructions` (String), `default_sets` (Integer), `default_reps` (Integer)
- **`workout_logs`**: `user_ref` (Document Reference -> users), `exercise_name` (String), `sets` (Integer), `reps` (Integer), `logged_date` (DateTime), `notes` (String)

## Design System (Crisp Light Athletic)
- Background: `#F7F8FA` | Surface/Card: `#FFFFFF` (1px `#E4E7EC` border)
- Primary Text: `#111827` | Secondary Text: `#6B7280`
- Primary Accent: `#FF5A36` | Error: `#DC2626` | Success: `#16A34A`
- Typography: `Plus Jakarta Sans` / `Inter`

## Tools We Use
- FlutterFlow Studio, Firebase (Auth + Firestore), Gemini API, Antigravity, GitHub (`buildeer-cooke`)

## Roles
- **Design Lead:** *(name)*
- **Data Lead:** *(name)*
- **AI Lead:** *(name)*
