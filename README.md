# 🎯 Habit Tracker

A beautiful, modern habit tracking web application with a **365-day heatmap visualization**, **personalized user profiles**, and **Apple Glass UI** with interactive cursor effects.

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## ✨ Features

### 🆕 User Profile System
- **Unique Username Generation** - Auto-generated usernames like "BravePhoenix42"
- **Personalized Greetings** - Time-based messages (Good morning/afternoon/evening)
- **Profile Statistics** - Track total habits, check-ins, and best streaks
- **Avatar Selection** - 16 emoji avatars to choose from
- **First-Time Onboarding** - Welcome modal for new users

### 🎨 Apple Glass UI
- **Cursor Spotlight** - Glowing effect that follows your cursor
- **3D Card Tilt** - Cards tilt toward cursor on hover
- **Click Ripples** - Beautiful ripple animations on click
- **Enhanced Glassmorphism** - Stronger blur, gradient borders, light reflections
- **Smooth Interactions** - Buttery smooth animations throughout

### 📊 Core Habit Tracking
- **365-Day Heatmap** - GitHub-style contribution graph for each habit
- **🔥 Smart Streak Tracking** - Different calculation logic for good vs bad habits
- **📅 Multiple Views** - Dashboard, Weekly, Monthly, and Yearly overviews
- **💾 Local Storage** - All data saved in your browser (100% private)
- **📱 Responsive** - Works beautifully on mobile, tablet, and desktop
- **⚡ Fast & Lightweight** - Pure HTML/CSS/JavaScript, no frameworks

## 🚀 Quick Start

1. **Clone or download** this repository
2. **Open** `index.html` in your web browser
3. **Welcome!** First-time users will see a welcome modal:
   - Generate or enter your unique username
   - Choose your avatar
   - Click "Get Started!"
4. **Start tracking!** Add your first habit and begin building streaks

No installation, no setup, no server required!

## 📖 How to Use

### Adding a Habit

1. Click the **"+ Add Habit"** button
2. Enter a habit name (e.g., "Morning Meditation")
3. Choose **Good** or **Bad** habit type
4. Select an icon from the grid
5. Click **"Create Habit"**

### Daily Check-ins

- Click **"Mark as Done"** button on any habit card
- The heatmap updates instantly
- Your streak counter increases automatically

### Viewing Progress

- **Dashboard**: See all habits with 365-day heatmaps
- **Weekly**: 7-day calendar view per habit
- **Monthly**: Statistics and completion rates
- **Yearly**: 12-month trend analysis

## 🎨 Design Philosophy

The app features a **premium, minimal aesthetic** with:

- **Dark Mode**: Easy on the eyes, modern look
- **Glassmorphism**: Translucent cards with backdrop blur
- **Smooth Animations**: Delightful micro-interactions
- **Color-Coded**: Green for good habits, red for bad habits
- **Visual Feedback**: Instant updates and hover effects

## 📁 Project Structure

```
habit-tracker/
├── index.html          # Main HTML structure
├── styles.css          # Design system with Apple Glass UI
├── data.js             # Data layer with localStorage
├── streak.js           # Streak calculation algorithms
├── charts.js           # Heatmap and visualization components
├── user.js             # User profile management ✨ NEW
├── cursor-effects.js   # Interactive cursor effects ✨ NEW
├── app.js              # Main application logic
└── README.md           # This file
```

## 🔧 Customization

All colors are defined as CSS custom properties in `styles.css`:

```css
:root {
  --accent-purple: #667eea;
  --accent-teal: #0ba360;
  --accent-green: #10b981;
  --accent-red: #ef4444;
  /* ... customize these! */
}
```

## 💡 Tips for Success

1. **Start Small**: Begin with 2-3 habits
2. **Be Consistent**: Check in at the same time daily
3. **Use the Heatmap**: Visual streaks are motivating!
4. **Review Weekly**: Check your weekly progress every Sunday
5. **Celebrate Milestones**: Reward yourself at 30, 60, 90 days

## 🌟 Advanced Features

### Streak Logic

**Good Habits:**
- Counts consecutive days with check-ins
- Streak breaks if you miss a day

**Bad Habits:**
- Counts consecutive days WITHOUT the habit
- Resets to 0 when you perform the bad habit

### Data Persistence

All data is stored in your browser's localStorage:
- Habits and their details
- All check-in history
- Persists across browser sessions
- No data leaves your device

### Responsive Design

- **Desktop** (>768px): Full layout with all features
- **Tablet** (≤768px): Optimized grids
- **Mobile** (≤480px): Touch-optimized single column

## 🛠️ Browser Compatibility

Works on all modern browsers:

- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

Requires JavaScript enabled and localStorage support.

## 📊 Sample Data

The app includes 4 sample habits:

1. 🏃 **Morning Exercise** (Good) - 30 days history
2. 📚 **Read Books** (Good) - 60 days history
3. 🧘 **Meditation** (Good) - 45 days history
4. 📱 **Social Media Scrolling** (Bad) - 50 days history

Delete these and add your own!

## 🔐 Privacy

- **100% Local**: No servers, no tracking, no analytics
- **No Account Required**: Start using immediately
- **Your Data**: Stays in your browser only
- **Export/Import**: Currently manual (copy localStorage)

## 🐛 Troubleshooting

**Habits not saving?**
- Check if cookies/localStorage is enabled
- Try a different browser
- Clear browser cache and reload

**Heatmap not showing?**
- Refresh the page
- Check if JavaScript is enabled
- Ensure you're viewing in a modern browser

**Visual issues?**
- Update your browser to the latest version
- Try disabling browser extensions
- Clear browser cache

## 📝 Future Ideas

Potential enhancements (PRs welcome!):

- [ ] Export/import data as JSON
- [ ] Custom color themes
- [ ] Habit categories and tags
- [ ] Daily notes/journal
- [ ] Browser notifications
- [ ] Dark/light theme toggle
- [ ] Multiple habit lists
- [ ] Goal milestones
- [ ] Share achievements

## 📜 License

MIT License - feel free to use, modify, and distribute!

## 🙏 Credits

- **Icons**: Emoji (native)
- **Fonts**: [Inter](https://fonts.google.com/specimen/Inter) by Google Fonts
- **Design Inspiration**: Modern UI trends, GitHub contribution graph

## 💬 Support

Having issues or questions?

1. Check the [walkthrough.md](brain/5d1cb65f-6641-4215-981c-32994b825a6d/walkthrough.md) for detailed documentation
2. Review the code comments in each file
3. Open an issue (if applicable)

---

**Made with ❤️ for building better habits!**

*Remember: Consistency beats perfection. One day at a time! 🔥*
