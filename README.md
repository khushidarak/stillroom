Stillroom

A quiet study timer with six moods, ten calm rooms, generated ambient music, and a local session history.

Pick how you feel, and Stillroom opens a room that matches. Each room has its own visuals, a small animated companion, its own generated music, and its own timer style.

Live app: https://khushidarak.github.io/stillroom/

Features
Mood picker: Focused, Tired, Anxious, Restless, Calm, and Playful each open a matching room. You can also browse all ten rooms.
Ten rooms: Dusk library, Washi stationery, Brutalist grid, Forest morning, Blueprint café, Espresso gauge, Circuit board, Rainy window, Vinyl lo-fi, and Night train.
Four timer modes: Stopwatch, Countdown, Pomodoro (25 minutes of work and 5 minutes of break by default), and Guess mode, where you estimate the time first and see how close you were.
Breathing guide: a short breathing circle before each session starts. You can skip it.
Generated music: every room's ambient sound is built in the browser with the Web Audio API. No audio files are downloaded.
Spotify shortcuts: each mood has a button that opens a Spotify search for music that fits it. Stillroom doesn't control Spotify playback.
Session history: save each session with its task, mood, mode, planned and actual time, and an optional note.
Weekly reflection: a summary of the last seven days, including focus time, session count, and how often Guess-mode estimates were close.
Using Stillroom
Open the app and choose a mood, or pick Choose my own room.
Optionally name your task.
Choose a timer mode and press Start.
Use Pause, Resume, or Stop as needed.
After you stop, add an optional note and save the session.

Keyboard shortcuts: Space starts, pauses, or resumes, and R resets.

Privacy

Stillroom runs entirely in your browser. Session history, mood choices, and settings are stored in your browser's localStorage and never sent to a server. Clearing your browser data removes them.

Run it locally

Stillroom is a single file, so no build step or install is needed.

Download or clone this repository.
Open index.html in any modern browser.
Deploy

The app is one static page, so it can be hosted on GitHub Pages:

Keep index.html at the top level of the repository.
In Settings → Pages, choose Deploy from a branch, select main, and choose / (root).
Open the URL GitHub shows after a minute or two.
Project structure
index.html   The whole app: markup, styles, and scripts
README.md    This file
Browser support

Current versions of Chrome, Edge, Firefox, and Safari. Audio starts after your first click or tap, as browsers require.
