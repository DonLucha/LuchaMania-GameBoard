# 🎭 LuchaMania Game Board 🎭

A high-energy, browser-based game board for livestreaming wrestling-themed trivia games. Built with HTML, CSS, and JavaScript. Integrated with Google Sheets for easy content management.

## Features

✨ **Interactive Gameplay**
- 2 Player/Team System with Score Tracking
- 4 Categories with 4 Questions Each
- Dynamic Point Values (1, 5, 7, 10)
- 30-Second Timer with Warning Alerts (prominently displayed in modal)
- Turn Tracker

🎪 **Special Spaces**
- **Whammy**: Lose points and your turn
- **Daily Double**: Double your points!
- **Decision Time**: Choose your point value

🎬 **Visual & Audio**
- Wrestling-themed dark arena aesthetic
- Neon cyan and magenta accents
- Flashy animations and transitions
- Sound effects (Web Audio API + optional MP3s)
- OBS-optimized 1920x1080 resolution
- **PROMINENT TIMER** displayed in the question modal with pulsing glow

📊 **Google Sheets Integration**
- Load questions directly from a shared Google Sheet
- Easy editing of categories, questions, and answers
- CSV format support

## Installation & Setup

### Step 1: You're Ready! 🚀

The repository is already created and files are uploaded!

### Step 2: Enable GitHub Pages

1. Go to your repository settings: **Settings** → **Pages** (left sidebar)
2. Under **Build and deployment**:
   - **Source**: Select **Deploy from a branch**
   - **Branch**: Select **main** and **/(root)**
   - Click **Save**

3. **Wait 1-2 minutes** for deployment
4. Your game is live at: 
   ```
   https://DonLucha.github.io/LuchaMania-GameBoard/
   ```

### Step 3: Test Locally (Optional)

```bash
# Clone the repository
git clone https://github.com/DonLucha/LuchaMania-GameBoard.git
cd LuchaMania-GameBoard

# Open in your browser
open index.html  # macOS
start index.html # Windows
# Or just drag index.html into your browser
```

### Step 4: Set Up Google Sheets Integration

1. Create a Google Sheet with this structure:

| Category | Points | Question | Answer |
|----------|--------|----------|--------|
| Wrestlers | 1 | Who is the most popular wrestler? | The Rock |
| Wrestlers | 5 | Name a legendary tag team. | The Hardy Boyz |
| ... | ... | ... | ... |

2. Share the sheet:
   - Click **Share** (top-right)
   - Set to **Anyone with the link** → **Viewer**
   - Copy the share link

3. In the game board, paste the link in the **Google Sheets** input field
4. Click **LOAD FROM SHEETS**

## How to Use

### Starting the Game

1. Open the game at your GitHub Pages URL (or locally)
2. Enter Team/Player names in the input fields
3. Click any question button to start

### Playing

1. **Answer the Question**: The question appears in the modal with a **HUGE timer** at the top
2. **Reveal Answer**: Click "REVEAL ANSWER"
3. **Award Points**: Click ✓ CORRECT or ✗ INCORRECT
4. **Special Spaces**: Follow on-screen prompts for Whammy, Daily Double, or Decision Time
5. **Switch Turns**: Teams alternate after their turn

### Controls

- **RESET GAME**: Clear all scores and resets the board
- **END GAME**: Declare winner and show results
- **LOAD FROM SHEETS**: Import questions from Google Sheets

## Customization

### Change Categories/Questions

Edit the `gameState.categories` array in `js/main.js`:

```javascript
categories: [
    {
        name: 'Your Category',
        questions: [
            { points: 1, question: 'Q1?', answer: 'A1', used: false, special: null },
            { points: 5, question: 'Q2?', answer: 'A2', used: false, special: 'daily-double' },
            // ...
        ]
    },
    // ...
]
```

### Change Colors/Theme

Edit the CSS color values in `css/style.css`:

```css
/* Main neon colors */
--neon-cyan: #00ffff;
--neon-magenta: #ff0096;
--neon-yellow: #ffff00;
```

### Add MP3 Sound Files

1. Create an `assets/sounds/` folder
2. Add your MP3 files:
   - `correct.mp3`
   - `incorrect.mp3`
   - `timer-warning.mp3`
   - `whammy.mp3`

The game will use these instead of Web Audio beeps if available.

## Timer Display

The timer is now **prominently displayed** in the question modal:
- ✅ **HUGE** (5rem font size = 80px)
- ✅ **Bright yellow** with glowing aura
- ✅ **Positioned at the top center** of the modal
- ✅ **Animated pulsing glow** effect
- ✅ **Changes to orange/red** when under 10 seconds
- ✅ **Scales up and flashes** during warning phase

This makes the countdown impossible to miss during gameplay!

## Technical Stack

- **HTML5**: Semantic structure
- **CSS3**: Animations, gradients, flexbox, grid
- **Vanilla JavaScript**: No frameworks, OOP patterns
- **Web Audio API**: Dynamic sound generation
- **Google Sheets API**: CSV export for data loading

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support (iOS 14+)
- OBS Browser Source: ✅ Fully compatible

## OBS Setup

1. In OBS, add a **Browser Source**
2. Set URL to your GitHub Pages URL:
   ```
   https://DonLucha.github.io/LuchaMania-GameBoard/
   ```
3. Set resolution to **1920x1080**
4. Enable **Control audio via OBS** if using MP3s
5. Refresh and position on your scene

## Tips for Streaming

- **Team Names**: Edit live during intro
- **Questions**: Load from Google Sheets before each match
- **Audio**: Use OBS audio mixer to balance game sounds with stream music
- **Fullscreen**: Press F11 for true fullscreen in browser before streaming
- **Timer**: It's now HUGE and glowing - perfect for viewers to see!

## License

Free to use and modify. No attribution required.

## Support

For issues or feature requests, create an issue on GitHub.

---

**Made with 🎭 and 💪 for wrestling fans everywhere!**

**Your game is ready to go LIVE! 🚀**