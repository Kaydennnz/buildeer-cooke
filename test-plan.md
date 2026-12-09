# Test Plan — Buildeer (Workout Builder)

## 1. Authentication & Profile
- [ ] Sign up with blank fields → shows clear validation errors.
- [ ] Sign up with mismatched passwords → shows *"Passwords do not match"* error.
- [ ] Sign up with valid details → creates account in Firebase Auth & `users` doc in Firestore, logs in.
- [ ] Log out from `ProfilePage` → returns to `LoginPage`.
- [ ] Log in with wrong password → shows clear error message without crashing.
- [ ] Edit `ProfilePage` (age, goal, fitness level, free days) and save → persists in Firestore after reload.

## 2. Exercise Library & Detail
- [ ] Loading indicator shows while `exercises` loads from Firestore.
- [ ] Empty state message shows when search/filter has no matches.
- [ ] Tapping an exercise opens `ExerciseDetailPage` with instructions and recommended sets/reps.

## 3. Workout Logging & Progress
- [ ] Log a workout with blank or invalid sets/reps (e.g., `0` or negative) → blocked with clear error message.
- [ ] Create, edit, and delete a workout log → updates Firestore and UI immediately.
- [ ] Empty state shows when user has no logged workouts yet.
- [ ] Progress chart updates when new workouts are logged.

## 4. AI Weekly Plan (Gemini API)
- [ ] Generate plan with valid goal & free days → shows loading indicator, then displays formatted weekly plan.
- [ ] Test with no internet or API error → shows friendly error message without crashing.
- [ ] Test with quote marks or newlines in input → does not break JSON body.
