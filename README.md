# Turn Meter 2

Per-task time tracker for running several AI-eval tasks in parallel. Each task's time = your work + the assistant's generation time; pauses don't count.

Live: https://likelystudying.github.io/turn-meter2/

## How it works

- **Two buttons per task: Turn and Generating.** Turn = your time (prompting, reviewing, testing). Generating = the model's time. Starting one stops the other; pressing a running one stops it.
- **One turn at a time.** Starting a turn in one task stops your turn in any other task.
- **15-minute checks** while generating: a chime asks *Still generating* or *Done generating*. Unanswered, counting stops at the check time.
- **Target 6:00 per task** (under 4:00 is rejected and unpaid), with a 4:00 mark. Chimes at 4:00 and 6:00.
- **Hubstaff strip.** ON while a turn is running in any task, OFF otherwise. *Hubstaff today* = turn time only.
- **Sidebar** groups tasks: Check due, Turn, Done generating, Generating, Paused, Not started, Finished.

Single static page (`index.html`), no build step. Data is stored in this browser's localStorage; use Backup and restore to move it. Click the page once after loading so the chime can play (Chrome needs one click before it allows sound).
