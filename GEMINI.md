# Project Brief — Buildeer (Project 17: Workout Builder)

## App Name & Project Number
- **App Name:** Buildeer
- **Project #:** 17 — Workout Builder (`STARTER`)
- **Team Name:** Team Cooked
- **Members:** DATU JOHARI I. ESMAIL, Al-kaizer Jailadi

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

## Design System (Dark + Orange — Figma Workout UI Kit)
- Background Gradient: `#353A40` → `#121416` | Surface/Card: `#222529` (1px `#505962` border) | Input Fill: `#3F3F46`
- Primary Text: `#FFFFFF` | Secondary Text: `#A1A1AA` | Hint Text: `#C6C6C6`
- Primary Accent: `#F06500` | Secondary Accent: `#FFA05C` | Error: `#DC2626` | Success: `#16A34A`
- Typography: `DM Sans`

## Tools We Use
- FlutterFlow Studio, Firebase (Auth + Firestore), Gemini API (`gemini-4-hydrogen`), Antigravity, Codex (in FlutterFlow AI Agent), Figma, GitHub (`buildeer-cooke`)

## Roles
- **Design & AI Lead:** DATU JOHARI I. ESMAIL
- **Data Lead:** Al-kaizer Jailadi
