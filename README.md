# Sudyflow

Sudyflow is a study timer and calendar that runs in the browser.

## Use Sudyflow

Serve this folder over HTTP for local development or HTTPS in production. For example, run `python3 -m http.server 8000` from the project folder and open `http://localhost:8000`. GitHub Pages can publish from `main` at the repository root.

Sign in with an existing Sudyflow account. Study history, notes, and timer settings are stored separately for each account in the current browser. If this browser contains history from before sign-in, use **Import study history from this browser** while signed in to the account that owns it.

- **Timer** — Set study and break lengths, start or pause the countdown, and review the week’s study time. The browser schedules each five-second chime when the timer starts so a minimized window can still ring while the browser and audio remain active. If the browser suspends audio, Sudyflow tries to play the missed chime when you return.
- **Calendar** — Select a date to add or edit sessions, log questions completed, or write notes. The monthly summary plots daily study time and question counts.
- **Study buddy** — The snow leopard cub roams the Timer and Calendar views. It walks, runs, jumps, and waves, and it cheers you on after study sessions and question practice. Use **Hide buddy** to turn it off. The system's reduced-motion setting keeps the cub still.

[MIT License](LICENSE)
