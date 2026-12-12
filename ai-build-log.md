# AI Build Log (Minimum 10 Specific Entries)

| Date | Who | Tool | What we asked | What happened | What we changed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-09 | Kayden | Antigravity (FlutterFlow AI Agent) | Set up Theme Settings (`#F7F8FA`, `#FFFFFF`, `#FF5A36`, `Plus Jakarta Sans`), `users` Firestore schema, `LoginPage`, and `SignUpPage` with form validation. | Initial push was blocked because Firebase config files were not uploaded yet. | Connected Firebase (`buildeer-0cz0r3`), enabled Email/Password Auth, generated config files, and pushed `theme.dart`, `schema.dart`, `LoginPage`, and `SignUpPage`. |
| 2026-12-12 | Datu | Antigravity + Figma MCP | Mapped our 9 Buildeer screens to the Dark + Orange Figma Workout UI Kit and extracted exact hex colors, gradients, radii, and font styles. | Workbook brief originally used a light palette, while the chosen Figma kit used dark `#353A40`/`#121416` with `#FFA05C`/`#F06500`. | Adopted the Dark + Orange palette in `GEMINI.md` and created a step-by-step FlutterFlow build plan starting from `LoginPage`/`SignUpPage`. |
| 2026-12-12 | Datu | FlutterFlow AI Agent (Claude Opus 5.5) | Restyle `theme.dart`, `LoginPage`, and `SignUpPage` to match the Dark + Orange Figma `login` and `create account` screens. | Initial `gemini-4-hydrogen` selection failed on `--effort` flag and an earlier push hung; `theme.dart` + both pages then pushed cleanly. | Switched the FlutterFlow AI Agent model to Claude Opus 5.5, approved the plan, and verified `login_page.png` and `sign_up_page.png` previews. |
| 2026-12-12 | Datu | FlutterFlow AI Agent (Claude Opus 5.5) | Build `HomePage` from the Figma `Homeage` frame with welcome card, weekly progress bar, next/last workout cards, and floating bottom nav pill. | Old neon-lime template UI was still on `HomePage`. | Replaced `HomePage` completely with the Dark + Orange layout and wired navigation to all core pages. |
| 2026-12-13 | Datu & Al-kaizer | FlutterFlow AI Agent + Firebase Console | Build `ExerciseLibraryPage` and `ExerciseDetailPage` from Figma `goals`/`workout` and seed `exercises` in Firestore. | `exercises` collection started empty, and the search bar hint text was too dark to read on `#161512`. | Added beginner exercises (`Wall Push-Ups`, `Dumbbell Curl`, `Bulgarian Split Squat`) in Firestore and brightened search hint text to `#C6C6C6`. |
| 2026-12-13 | Al-kaizer | FlutterFlow AI Agent (Codex / GPT-6-Luna) | Build `LogWorkoutPage` (create/edit/delete) and `ProgressPage` (chart + history) from Figma `workout` and `history`. | First pass used a progress bar instead of a chart and lacked editable date picker and working `This Week`/`All Time` filters. | Ran a polish pass adding an editable date picker on `LogWorkoutPage`, working `This Week`/`All Time` filters, and a Mon–Sun `#FFA05C` bar chart. |
| 2026-12-13 | Datu | FlutterFlow API Calls + Codex | Set up `AskGemini` (`gemini-4-hydrogen`) and build `AIPlanPage` with `cleanPromptText` Custom Function. | Initially sent literal `"[prompt variable pill here]"` text in the JSON body instead of binding the `prompt` variable. | Bound the `prompt` variable pill in `AskGemini`, added `answer` JSON path (`$.candidates[0].content.parts[0].text`), and verified `200` test response. |
| 2026-12-13 | Al-kaizer | FlutterFlow AI Agent (Codex) | Build `ProfilePage` from Figma `profile`/`Settings` with editable user fields, workout streak, and Firebase Auth log out. | `Age` needed safe string-to-int parsing from text input. | Added `parseAge` Custom Function, pre-filled fields from `users`, and wired `Log Out` back to `LoginPage`. |
| 2026-12-13 | Al-kaizer & Datu | Antigravity (Firebase Rules Author) | Write `firestore.rules` to lock down `users`, `exercises`, and `workout_logs` to authenticated owners. | Initial strict `hasRequiredFields` blocked FlutterFlow's two-step `createAccount` + `update` flow, causing `Missing or insufficient permissions`. | Updated `firestore.rules` to allow FlutterFlow's standard user fields and two-step writes while keeping strict owner-only scoping, then published in Firebase Console. |
| 2026-12-13 | Al-kaizer & Datu | FlutterFlow AI Agent (Codex) | Fix `Firestore Security Rules Error on Container` on `HomePage` and `ProfilePage` in Run Mode. | `HomePage` and `ProfilePage` queries on `workout_logs` lacked `user_ref == currentUser.ref`, and `ProfilePage` needed merge writes if a `users` doc was missing. | Added `user_ref == currentUser.ref` filters to all `workout_logs` queries, updated `ProfilePage` to use merge writes, and verified `SignUpPage` writes `uid` and `created_time`. |

---

## Team Reflection (Write in your own words before submission)

### Where did AI help you the most?


### When was AI wrong, and how did you notice?


### What would you do differently on your next app?

