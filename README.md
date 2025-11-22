# ⏱️ Stopwatch Web Application

A sleek, interactive stopwatch built with vanilla JavaScript that runs directly in your browser. Track time with precision, record unlimited laps, and analyze your performance with automatic fastest/slowest lap detection.

![Stopwatch Demo](https://img.shields.io/badge/demo-live-brightgreen) ![License](https://img.shields.io/badge/license-MIT-blue) ![JavaScript](https://img.shields.io/badge/javascript-vanilla-yellow)

## ✨ Features

- **⏯️ Start/Pause Control** - Single button to start and pause timing
- **🔄 Reset Function** - Clear timer and all lap data instantly
- **🏁 Lap Tracking** - Record unlimited lap times without stopping the main timer
- **📊 Smart Analysis** - Automatically highlights fastest (green) and slowest (red) laps
- **🎯 Precision Timing** - Accurate to 1/100th of a second (10ms intervals)
- **📱 Responsive Design** - Works seamlessly on desktop, tablet, and mobile
- **🎨 Modern UI** - Clean gradient background with glassmorphism effects
- **💾 No Backend Required** - Pure frontend, no data stored externally
- **⚡ Lightweight** - Single HTML file, no dependencies

## 🚀 Demo

[Live Demo](#) *(Add your GitHub Pages link here)*

## 📸 Screenshots

```
┌─────────────────────────────┐
│        Stopwatch            │
├─────────────────────────────┤
│                             │
│       00:15.43              │
│                             │
├─────────────────────────────┤
│  [Start] [Lap] [Reset]      │
├─────────────────────────────┤
│  Lap Times                  │
│  • Lap 3: 00:05.12 (fast)   │
│  • Lap 2: 00:06.89          │
│  • Lap 1: 00:03.42 (slow)   │
└─────────────────────────────┘
```

## 🛠️ Installation

### Option 1: Download and Run Locally

1. Clone the repository:
```bash
git clone https://github.com/yourusername/stopwatch-app.git
```

2. Navigate to the project folder:
```bash
cd stopwatch-app
```

3. Open `stopwatch.html` in your browser:
```bash
# On macOS
open stopwatch.html

# On Linux
xdg-open stopwatch.html

# On Windows
start stopwatch.html
```

### Option 2: Direct Download

1. Download the `stopwatch.html` file
2. Double-click to open in your default browser

### Option 3: Use Online

Simply visit the [live demo](#) - no installation needed!

## 💻 Usage

### Basic Operations

1. **Start Timing**
   - Click the green "Start" button to begin
   - The timer starts counting immediately

2. **Record Laps**
   - Click the blue "Lap" button while timer is running
   - Lap times appear below with interval and total time

3. **Pause Timer**
   - Click the orange "Pause" button to stop timing
   - Resume by clicking "Start" again

4. **Reset Everything**
   - Click the red "Reset" button to clear timer and laps
   - Returns everything to 00:00.00

### Understanding Lap Display

- **Top number** (bold): Interval time for that specific lap
- **Bottom number** (smaller): Total elapsed time when lap was recorded
- **Green highlight**: Fastest lap interval
- **Red highlight**: Slowest lap interval

## 🎯 Use Cases

- **🏃 Fitness & Sports** - Track workout intervals, running laps, circuit training
- **🍳 Cooking** - Time multiple dishes or cooking stages
- **📚 Study Sessions** - Pomodoro technique, focus time tracking
- **🎮 Gaming** - Speedrun attempts, level completion times
- **⚽ Sports Practice** - Sprint times, drill intervals
- **🔬 Science Experiments** - Precise time measurements
- **🎵 Music Practice** - Track practice session durations

## 🏗️ Technical Details

### Built With

- **HTML5** - Structure and markup
- **CSS3** - Styling with modern features (flexbox, gradients, backdrop-filter)
- **Vanilla JavaScript** - No frameworks or libraries

### Browser Compatibility

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Opera 76+

### Key Functions

```javascript
formatTime(ms)      // Converts milliseconds to MM:SS.CS format
startPause()        // Toggles timer running state
reset()             // Clears timer and lap data
addLap()            // Records current time as new lap
displayLaps()       // Renders lap list with fastest/slowest highlighting
```

## 📁 Project Structure

```
stopwatch-app/
│
├── stopwatch.html          # Complete application (single file)
├── README.md              # This file
└── LICENSE                # MIT License
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions

- [ ] Add sound alerts for lap recording
- [ ] Export lap times to CSV
- [ ] Dark/light theme toggle
- [ ] Countdown timer mode
- [ ] Keyboard shortcuts
- [ ] Save sessions to local storage
- [ ] Multiple stopwatch instances
- [ ] Customizable time format

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Your Name**
- GitHub: [Hemanth](https://github.com/Hemanthps007)
- LinkedIn: [Hemanth](https://www.linkedin.com/in/hemanth-ps-37b970309/)

## 🌟 Acknowledgments

- Inspired by classic stopwatch applications
- Icons and design influenced by modern web standards
- Built as a learning project for web development

## 📮 Support

If you found this helpful, please ⭐ star the repository!

For issues or questions:
- Open an issue on GitHub
- Contact: pshemanth2@gmail.com

---

**Made with ❤️ and JavaScript**
