# Looper Timer

A minimal, elegant countdown timer for Windows with infinite repeat functionality. Perfect for productivity techniques like the Pomodoro method, [breadcrumb technique](https://youtu.be/FQG9XhMUxkE?si=8sZCZMlbospFnyt0) , or any workflow requiring regular time-based reminders.

![Looper Timer Screenshot](/resources/screenshot.png)

## Features

- ⏱️ **Customizable Duration** - Set hours, minutes, and seconds
- 🔁 **Infinite Repeat** - Timer automatically restarts when it reaches zero
- 🎵 **Audio Notification** - Plays a sound when timer completes
- 📊 **Cycle Counter** - Tracks how many times the timer has completed
- ⏸️ **Pause/Resume** - Full control over timer state
- 🎨 **Clean UI** - Minimalist black interface with smooth animations
- 📈 **Progress Bar** - Visual indication of time remaining
- 👻 **Auto-hide Controls** - UI elements fade when mouse is away for distraction-free use

## Use Cases

- **Breadcrumb Method** - Get reminded every X minutes to stay on track
- **Pomodoro Technique** - Work in focused intervals with automatic breaks
- **Interval Training** - Perfect for workout routines
- **Reminder System** - Regular notifications for any repetitive task
- **Time Tracking** - Monitor how many cycles you complete in a session

## Installation

### Download Pre-built Binary

1. Go to [Releases](https://github.com/TheNewUser08/Timer-App/releases)
2. Download the latest `.exe` file
3. Run the installer or portable version

### Build from Source

```bash
# Clone the repository
git clone https://github.com/TheNewUser08/Timer-App.git
cd timer-app2

# Install dependencies
npm install

# Run in development mode
npm run dev

# Build for production
npm run build:win
```

## Usage

1. **Set Time** - Click on hours, minutes, or seconds to input your desired duration
2. **Start Timer** - Click the start button (visible when hovering)
3. **Enable Repeat** - Toggle the "Repeat" switch in the bottom-right corner
4. **Pause/Resume** - Use the pause and continue buttons as needed
5. **Reset** - Click reset to clear the timer and cycle count

### Keyboard Shortcuts

- Hover over the window to reveal controls
- Click on time fields to edit while paused

## Tech Stack

- **Electron** - Desktop application framework
- **Vue 3** - Reactive UI framework
- **Vite** - Fast build tool
- **Tailwind CSS** - Utility-first styling

## Development

### Install

```bash
npm install
```

### Development

```bash
npm run dev
```

### Build

```bash
# For Windows
npm run build:win

# For macOS
npm run build:mac

# For Linux
npm run build:linux
```

## Recommended IDE Setup

- [VSCode](https://code.visualstudio.com/) + [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) + [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar)

## Project Structure

```
timer-app2/
├── src/
│   ├── main/           # Electron main process
│   ├── preload/        # Preload scripts
│   └── renderer/       # Vue application
│       ├── src/
│       │   ├── App.vue # Main timer component
│       │   └── assets/ # Fonts, sounds, etc.
│       └── index.html
├── resources/          # App icons
└── package.json
```

## Configuration

The timer automatically saves its state. You can modify the sound file by replacing `src/renderer/src/assets/TimerSoundTrim.mp3` with your own audio file.

## License

MIT License - Feel free to use and modify as needed.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Acknowledgments

- Font: Oswald Variable Font
- Built with Electron + Vue + Vite

---

Made for focus and productivity 🎯
