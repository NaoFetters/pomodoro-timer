# pomodoro-timer

A minimal Pomodoro timer that runs in the browser — one HTML file, no build step, no dependencies.

## Features

- 25-minute focus sessions and 5-minute short breaks
- Start / pause and reset controls
- Tracks completed focus sessions
- Updates the browser tab title with the remaining time
- Responsive layout with a dark theme

## Usage

Open `index.html` in any modern browser, or serve it locally:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Customization

The session lengths live near the top of the `<script>` block:

```js
const DURATIONS = { focus: 25 * 60, break: 5 * 60 };
```

Change the numbers to adjust the timer (values are in seconds).

## License

MIT
