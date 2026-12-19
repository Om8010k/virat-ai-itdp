# Virat AI — ITDP Voice Governance Assistant

Voice-first governance assistant for Integrated Tribal Development Project (ITDP) offices. Built as a zero-dependency single-file web application (`index.html`) with strict English (`en-IN`), Hindi (`hi-IN`), and Marathi (`mr-IN`) language matching, barge-in interruption handling, speaker-safe echo protection, RBAC preview roles (`PO`, `APO`, `DEPT`, `EMP`), offline-first `localStorage` persistence, and 13 governance modules.

## Quick Run (Local HTTPS / Localhost)

Do **not** open `index.html` via `file://` if you want one-time microphone permission to persist across reloads. Serve the folder over `localhost`:

```powershell
cd d:\shri_ai
python -m http.server 8000
```

Open:

```text
http://127.0.0.1:8000/index.html
```

## Deploy to GitHub + Render Static Site

1. Push `index.html`, `render.yaml`, and `README.md` to your GitHub repository.
2. In Render, choose **New + -> Static Site** (or **Blueprint** to auto-read `render.yaml`).
3. Leave **Build Command** empty and set **Publish Directory** to `.`.
4. Render serves HTTPS automatically, which enables persistent microphone permission on Chrome/Edge (laptop & Android) and Safari.

### Optional Backend Sync

By default, static hosting keeps all mutations safely in `localStorage` (`virat_ai_itdp_v4`) and shows the pending count inside **Audit & Safeguards**. If you attach a real authenticated backend exposing `POST /api/governance/sync`, set before boot:

```html
<script>window.VIRAT_ENABLE_API_SYNC = true;</script>
```

> **Production Security Note:** The current static demo uses client-side role switching (`PO`, `APO`, `DEPT`, `EMP`) for demonstration only. Before storing real employee or citizen records in production, enforce server-side authentication (OIDC/SSO), session-backed RBAC authorization, encrypted transport/storage, and audit logging on a backend API.

## Cross-Platform Testing Checklist

### Windows / macOS Laptop (Chrome & Edge)
1. Open `http://127.0.0.1:8000/index.html` (or your HTTPS Render URL).
2. Click the orb once and allow microphone access once.
3. Run the natural 4-slot conversation:
   - `"Assign a new task."` -> `"Ashram School Construction."` -> `"Inspect the construction progress."` -> `"30 December 2026."` -> `"Amit Patil."` -> `"Yes."`
4. Test interruption:
   - While Virat AI speaks, say `"Stop. Show me the overdue tasks."` (switch to **Headset Barge-In** when wearing headphones for simultaneous live barge-in).
5. Test commands: `"Show my dashboard."`, `"How many tasks are pending?"`, `"Who reports to the Project Officer?"`, `"Show all active projects."`, `"Track Ashram School Construction."`, `"Give me today's office briefing."`
6. Check `viratVoiceDebug()` and `viratErrorLog()` in DevTools Console.

### Android Phone (Chrome)
1. Open the HTTPS Render URL (non-localhost LAN `http://192.168.x.x` blocks microphone on Android Chrome).
2. Tap the orb once to unlock Web Audio/TTS and grant mic permission.
3. Test **Speaker Safe** mode (default) to prevent speaker-to-mic feedback loops; switch to **Headset Barge-In** with wired/Bluetooth earbuds.
4. Rotate portrait <-> landscape and test switching apps (backgrounding pauses recognition per Android OS policy and resumes when foregrounded).
5. Verify EN / हिं / मरा mobile switcher at the top of the Voice screen and inside the slide-out sidebar footer.

### iPhone / iPad (Safari)
1. Open the HTTPS Render URL in Safari.
2. Note iOS/WebKit restrictions: continuous `SpeechRecognition` sessions stop periodically or require foreground taps; Safari may show limited or no `hi-IN` / `mr-IN` speech voices depending on installed iOS VoiceOver/Spoken Content voices.
3. If `SpeechRecognition` is unavailable, the compatibility banner appears and typed/keyboard dictation commands continue working without crashing.
4. Test **Print Review Sheet** button in **Audit / Review** — auto-print is disabled so iOS Safari never locks the UI.

## Browser & OS Limitations

- No web app can listen continuously when the browser tab is backgrounded, the screen is locked, or the OS revokes microphone access.
- Available `speechSynthesis` male/female voices depend on the operating system (Windows Edge Neural voices like Prabhat/Madhur/Manohar provide the best EN/HI/MR support). When only a female voice exists, Virat AI lowers pitch to `0.84` as a fallback.


Live Demo & Supported Commands

Live HTTPS URL: https://virat-ai-governance-assistant.onrender.com
How to use: Open in Chrome, Edge, or Brave, tap the orb once to allow microphone access, and speak or type in English (en-IN), Hindi (hi-IN), or Marathi (mr-IN).

Navigation & Screens
- Show me the dashboard.
- Go to tasks / Show parent tasks
- Open file movement
- Show letters and GRs / Extract the latest GR
- Open meetings and ATR
- Show field inspections
- Open schemes and budgets
- Show recurring cycles
- Open transfers
- Show alerts
- Open org and helplines
- Show audit trail / What changed
- Go home / Voice assistant

Tasks, Filters & Queries
- Show me all overdue tasks. / Show overdue tasks in Education.
- How many tasks are pending?
- Show completed tasks.
- Show tasks awaiting verification.
- Show blocked tasks.
- Who has maximum pendency?
- What is the pilot KPI? / On-time rate / AI accuracy / Acknowledgement rate
- Acknowledge task 1 / Verify task 1 / Escalate task 1

Directory, Hierarchy & Projects
- Show all employees in the Education Department.
- Tell me the details of the Assistant Project Officer.
- Who reports to the Project Officer?
- Who reports to the Assistant Project Officer?
- Show all active projects.
- Track the Ashram School construction project.
- Track file 1

Multi-Turn Task Creation & Draft Edits
- Assign a new task.
- Assign a task to Amit Patil to verify hostel solar lighting by tomorrow.
- Prepare quarterly report due next week.
- Yes / Confirm / No / Cancel
- Change the deadline to next week. / Make it critical. / Assign to Sunita Deshmukh.

Briefings, Approvals, ATR Batching & Transfers
- Give me today's office briefing. / Daily briefing / Weekly review
- Show department bottlenecks.
- Next approval -> Approve / Hold
- Remind Amit Patil
- Escalate all overdue / Escalate overdue Education
- Transfer open tasks from Amit Patil to Sunita Deshmukh
- Meeting minutes: Engineering to inspect road work in 3 days; Accounts to submit UC tomorrow. -> Approve all / Cancel draft
- Undo last action

Voice, Language, RBAC & Utilities
- Stop / Quiet / Repeat / Close / Scroll down / Go to top
- Switch to Hindi / Switch to Marathi / Switch to English
- Speaker safe mode / Headset barge-in mode
- Switch role to Project Officer / Switch role to APO / Switch role to Dept Head / Switch role to Employee
- Set a timer for 2 minutes
- Add a note: Check EMRS hostel register / Read my notes
- What time is it? / What is today's date?
- Emergency helpline / Tell me about PM-JANMAN
- Prepare review sheet / Sync status / Sync now / Export CSV / Backup JSON / Print
