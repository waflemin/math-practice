Daily Math Practice PWA

- Full existing question bank: 213 questions
- 15:00 active-time countdown
- Manual pause
- Auto-pause after 20 seconds without a tap
- Auto-pause when app goes into background
- Resume interrupted sessions
- Balanced shuffled deck; repeats only after deck cycles, except missed questions intentionally return 5–10 questions later
- First 3 questions favor quick facts
- Timer stops at 0:00 and lets the child finish the current question
- Persistent touch keypad; no system keyboard for numeric answers
- Correct-answer streak; wrong answers reset it
- Daily completion history and day streak stored locally
- Individual completed answers are not saved after the session
- End-of-session summary: questions, correct, accuracy, best streak

Upload all files to the root of waflemin/math-practice.

Update control:
- A subtle “↻ Reload app” button now appears at the bottom-right of the home screen.
- It requires confirmation before doing anything.
- Confirming unregisters the current service worker, clears PWA caches, and reloads with a cache-busting URL.
- Local practice history and an unfinished session are preserved because localStorage is not cleared.

v6:
- Moved “↻ Reload app” outside the main white home card.
- It remains low-emphasis, home-screen-only, and confirmation-protected.

v7:
- Added physical keyboard entry alongside the persistent touch keypad.
- 0–9 enter digits.
- Backspace/Delete erase the last digit.
- Enter/Return checks the answer.
- Keyboard activity also resets the 20-second inactivity timer.
- The app still does not focus an editable input, so the iPhone/iPad software keyboard does not automatically open.

v8:
- Home-screen 7-day history is forced into one horizontal row.
- Checked and unchecked day markers now use identical fixed marker/label geometry.
- Incomplete days use a centered open-circle marker.
- Removed helper copy under the 15-minute home title.
- Removed the explanatory note from the bottom of the main home card.
