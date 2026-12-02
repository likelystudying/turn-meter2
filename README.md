# Turn Meter 2

Per-task time tracker for running several AI-eval tasks in parallel. Each task's time = your work + the assistant's generation time; pauses don't count.

Live: https://likelystudying.github.io/turn-meter2/

## How it works

- **Three states per task.** *You* (prompting, reviewing, testing), *Generating*, *Paused*. Only one task can be in *You* at a time; starting work in one pauses your work in the others.
- **Prompt sent → generating.** Press it right after you submit a prompt. Each press is one turn (target: 5 per task; more is allowed but flagged).
- **15-minute checks.** Every 15 minutes from a generation's start, it chimes and asks *Still generating* or *Done generation*.
  - Unanswered: counting stops at the check time.
  - *Still generating*: counting resumes, and the time since the check counts, since it was still running.
  - *Done generation* after a check is due: the generation ends at the check time.
  - *Done generation* before a check: ends when you click.
- **Target 6:00 per task** (the rule since Dec 2; under 4:00 is rejected and unpaid), with a 4:00 mark. Chimes at 4:00 and 6:00.
- **Hubstaff strip.** Shows ON while you're working in any task, OFF when every task is generating or paused. *Hubstaff today* is your work time only.

Single static page (`index.html`), no build step. Data is stored in this browser's localStorage; use Backup and restore to move it. Click the page once after loading so the chime can play (Chrome needs one click before it allows sound).
