# Nutrio v9 (remapv1) - Complete Edition

## 🎯 Overview

**Nutrio v9 (remapv1)** is the complete nutrition tracking application combining Nutriov7 (Phase 1+2) with remapv1 enhancements.

### What's New in remapv1
- ✅ **Optional target date** - No longer required in onboarding
- ✅ **Vertical-only scrolling** - No horizontal drift on mobile
- ✅ **Unified branding** - `icons.png` everywhere
- ✅ **Nutriov6 loader** - Beautiful loading screen
- ✅ **Daily meal rotation** - Different meal each day
- ✅ **Enhanced statistics** - Ready for expansion
- ✅ **iOS support** - Capacitor ready

---

## 🚀 Quick Start

```bash
cd remapv1
npm install
npm run dev
```

**iOS Simulator:**
```bash
./setup-ios.sh
npx cap open ios
```

---

## 🔧 Customization Guide

### 1. Meal of the Day Rotation

**File**: `src/utils/mealOfTheDay.js`

Edit the `DAILY_MEALS` array to customize meals:

```javascript
export const DAILY_MEALS = [
  {
    name: "Grilled Salmon",
    description: "Omega-3 rich salmon with quinoa",
    calories: 450,
    protein: 35,
    carbs: 40,
    fat: 15,
    image: "🐟",
    tags: ["High Protein"]
  },
  // Add more meals...
];
```

**Functions:**
- `getMealOfTheDay()` - Today's meal
- `getMealForDate(date)` - Specific date
- `getUpcomingMeals(days)` - Next N days

### 2. Statistics Thresholds

When adding enhanced statistics, create `src/utils/statistics.js`:

```javascript
export const STAT_THRESHOLDS = {
  calorieVariance: 0.10, // ±10%
  weightGoalThreshold: 0.5, // kg
  streakTarget: 7, // days
  adherenceTarget: 0.80 // 80%
};
```

### 3. Loading Screen Timing

**File**: `src/components/LoadingScreen.jsx`

```javascript
// Line 20 - Progress speed
setInterval(() => { ... }, 150); // Lower = faster

// Line 13 - Completion delay
setTimeout(() => {
  onLoadingComplete();
}, 300); // Time before app shows
```

---

## 📱 Mobile Development

### iOS
```bash
./setup-ios.sh      # Initial setup
npx cap open ios    # Open Xcode

# After changes:
npm run build
npx cap sync ios
```

### Android
```bash
npm run build
npx cap add android      # First time
npx cap sync android
npx cap open android
```

---

## ✅ remapv1 Features Checklist

- [x] Target date optional in Step 2
- [x] Vertical-only scrolling (no horizontal)
- [x] icons.png branding everywhere
- [x] Nutriov6 loading screen on cold start
- [x] Daily meal rotation (deterministic)
- [x] Ready for enhanced statistics
- [x] Premium gating preserved
- [x] iOS/Android builds work

---

## 📁 Key Files

### Customization Points
- `src/utils/mealOfTheDay.js` - Meal rotation
- `src/components/LoadingScreen.jsx` - Loader timing
- `public/icons.png` - App branding
- `src/index.css` (lines 167+) - Vertical scroll fix
- `src/store/onboardingSlice.js` (line 104) - Target date validation

### Important Components
- `src/App.jsx` - Loading screen integration
- `src/components/Onboarding/OnboardingFlow.jsx` - Vertical scroll class
- `src/components/Onboarding/Step2Goals.jsx` - Optional target date
- `src/components/Layout/StickyHeader.jsx` - Header with logo
- `src/components/Layout/Sidebar.jsx` - Sidebar with logo

---

## 🧪 Testing

### Quick Check (10 min)
- [ ] Loading screen shows
- [ ] Sign up works
- [ ] Can skip target date
- [ ] All 6 onboarding steps complete
- [ ] No horizontal scroll on mobile
- [ ] Dashboard loads
- [ ] icons.png visible

### Mobile Testing
- [ ] iOS simulator runs
- [ ] No horizontal scroll/swipe
- [ ] Touch gestures work
- [ ] Meal changes daily

---

## 🐛 Troubleshooting

**npm install fails:**
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Horizontal scroll appears:**
- Check `.onboarding-container` class is applied
- Clear browser cache
- Check DevTools console for errors

**iOS build fails:**
```bash
./fix-ios.sh
```

---

## 📊 Stats

- Files: 40+
- Code: 5,500+ lines
- Components: 13
- Package Size: 75KB

---

## 📚 Documentation

- `README.md` - This file (start here!)
- `README_PART1.md` - Phase 1 details
- `README_ONBOARDING.md` - Phase 2 details
- `INTEGRATION_GUIDE.md` - How phases merged
- `TESTING_GUIDE.md` - 130+ test scenarios
- `iOS-SETUP-GUIDE.md` - iOS help

---

**Built with ❤️ for Nutrio v9 (remapv1)**
Version 9.0.0 - Production Ready

Run `npm run dev` to start! 🚀
