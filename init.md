BouderingBuddy is a web app that helps a climber with his / her craft.

For the tech stack we choose: nodejs, TypeScript, with SvelteKit, TailwindCSS in the frontend and Supabase in the backend.
For AI we will use Vercel AI SDK. OpenAI, Anthropic, Google Gemini API keys can be set as environment variables.

Here’s a concrete product spec you can start from and refine as you go.

## 1. Core user goals

The app should help a climber:

- Log every bouldering session quickly (indoor and outdoor).
- See progress over time in grades, styles, and attempt efficiency.
- Identify weaknesses (e.g., overhangs, slopers, left-shoulder moves).
- Plan focused training based on that data.

## 2. User personas

- **Casual gym climber**: Wants a simple log, basic stats, and streaks.
- **Progress‑oriented climber**: Wants detailed tagging, attempt counts, grade curves, and training suggestions.
- **Coach / data nerd**: Wants export, filters, leaderboards or team views (could be v2).

## 3. Data model (high level)

### User profile

- Basic: Name/handle, height, weight (optional), dominant hand, ape index.
- Climbing info: Max flashed grade, max project grade, preferred grading system (V, Font, etc.), gym(s) and home wall profiles.
- Objectives: Current focus (e.g., “first V6”, “better on slabs”), injuries to avoid.

### Session

- Date/time, location (gym or crag), indoor/outdoor.
- Session type: Bouldering, hangboard, strength/conditioning (for v2).
- Duration, RPE (session difficulty 1–10), notes (free text).

### Problem / climb log

Per problem:

- Name or identifier (e.g., gym “Blue #23”).
- Grade (support multiple systems, internal normalized grade).
- Wall angle: slab/vertical/overhang (or numeric degrees).
- Style tags: compression, crimps, slopers, tensiony, dyno, arete, coordination, etc.
- Hold type tags: crimp, pinch, sloper, pocket, jug.
- Features: top-out vs. finish hold, sit start, comp style, coordination.
- Attempts: number of attempts, outcome (flash, send, high point, still projecting).
- Time to send (optional).
- Video/photo attachment (for technique review; link to camera roll).
- Notes: beta, issues, tweaks.

## 4. Key features (v1)

### Quick logging flow

- “Start session” button: pick gym/location, grading system, wall.
- Fast add for new problem:
  - Minimal form: grade, result (flash/send/no send), attempts.
  - Optional advanced tags: style, wall angle, hold types, notes.
- Templates or “duplicate last problem” to reduce taps.
- Offline-first logging, sync later.

### Progress dashboard

- Grade progression over time:
  - Best send per session.
  - Rolling 4‑week best.
  - Flash grade vs. project grade.
- Volume metrics:
  - Problems per session, by grade band.
  - Attempts per send (efficiency).
- Style/angle insights:
  - Heatmap of volume/success by wall angle and style tags.
  - “You climb way more overhang than slab” type insight.
- Consistency:
  - Climbing streaks (days/week, weeks/month).
  - Total time on wall per week (estimates) if you track duration.

### Problem attempts & projects

- Project list view:
  - See all active projects with grade, style, gym, send status.
- Timeline for each project:
  - Attempts, progress notes, dates.
  - Video clips attached to attempts.
- “Retire project” vs. “Send” state.

### Technique & training notes

- Per-session notes:
  - Free text, plus quick tags like “felt strong on slopers”, “bad skin”, “tired”.
- Per-problem notes:
  - Beta notes, sequences (e.g., “right hand bump to right crimp, flag left”).
- Tag “pain/injury” occurrences (e.g., elbow, finger) to spot patterns.

## 5. Advanced / v2+ features

Pick a subset depending on your scope.

### Training recommendations (rule‑based to start)

- Simple logic rules:
  - If user sends high volumes of overhang crimps but low slab volume, suggest “slab volume week”.
  - If attempts per send skyrocket above grade X, highlight that grade band as a weakness.
- Suggested sessions:
  - “Power endurance session: 4×4 in V3–V4 range.”
  - “Footwork day: 90 minutes of slab in V1–V3.”

### Video analysis helpers

- Simple tools:
  - Tag videos to problems & attempts.
  - Side‑by‑side comparison of two attempts (just 2 videos, user scrubs manually).
- Later: integrate pose estimation or external tools if you want to go full nerd.

### Social / community

- Friends list and privacy controls.
- Activity feed: “Alice sent first V5 (Indoor, Moonboard style)”.
- Gym‑specific leaderboards or “monthly challenge” boards.
- Shared projects: multiple users attach attempts to same problem.

### Integrations

- Health/fitness platform sync (Apple Health, Google Fit) for:
  - Calories, heart rate, workout sessions.
- Wearables:
  - Use watch/phone sensors for session duration and rough intensity (later).
- Data export:
  - CSV/JSON export of all logs and tags for power users.

## 6. UX priorities

- **Speed first**: logging must be faster than just using Notes.
  - One-tap actions for “another of same grade, also sent”.
  - Autocomplete for problem names and tags.
- Smart defaults:
  - Remember last gym, grading system, wall angle, typical styles.
- Tagging without friction:
  - Prominent quick tag chips (slab, vert, overhang, dyno, etc.).
  - Ability to add custom tags but hide them behind a “more” menu.

## 7. Analytics & insights examples

Things you can show in app to make data feel valuable:

- “In the last 30 days you climbed 65 problems; most common grade: V4; hardest send: V6.”
- “You send V5 on vertical in ≤2 attempts on average, but V5 on overhang takes 6.5 attempts.”
- “90% of your sends use crimp holds; very little volume on slopers and pinches.”
- “Your highest weekly volume occurred 3 weeks ago and matched your best performance week.”

## 8. Technical considerations (high level)

Given your background, you can likely move quickly here:

- Client: React Native or Expo app.
- Local store: SQLite/WatermelonDB for offline‑first logging, background sync.
- Backend: Node/TypeScript with a simple REST or GraphQL API.
- Auth: Email + password or OAuth (Apple/Google) later.
- Analytics: Events for sessions, problems, tags to power insights.

***

If you tell me your own goals (e.g., current grade, gym vs outdoor focus, data geek level), I can trim this into a very opinionated MVP spec and a phased roadmap (MVP, v1.1, v2).


