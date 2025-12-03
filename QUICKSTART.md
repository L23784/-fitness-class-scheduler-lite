# 🚀 Quick Start Guide - FlexZone Fitness Scheduler

Get up and running in minutes!

## ⚡ 30 Second Setup

```bash
cd fitness
npm install
npm run dev
```

Open http://localhost:5173/ in your browser. Done! 🎉

---

## 📱 What You Get

A fully functional fitness class scheduler with:
- ✅ Add new classes with form validation
- ✅ View all scheduled sessions
- ✅ Delete classes with one click
- ✅ Auto-updating session counter
- ✅ Mobile-responsive design
- ✅ Beautiful gradient UI

---

## 📝 Using the App

### Add a Class

1. Fill in all form fields:
   - **Class Name**: e.g., "Yoga", "Spinning"
   - **Coach Name**: e.g., "Sarah Johnson"
   - **Date**: Pick from calendar
   - **Time**: Set time
   - **Capacity**: Max participants (e.g., 25)

2. Click **"Add Class"** button

3. Class appears in the schedule list instantly

### Delete a Class

1. Click the **✕** button on any class card
2. Class is removed immediately

### Monitor Capacity

- Total class count shown in badge at top of schedule
- Updates automatically

---

## 🎨 Customization Quick Tips

### Change Colors

Edit `/src/App.vue` in the `<style scoped>` section:

```css
/* Find this section */
.app-container {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

/* Change to your colors, e.g.: */
background: linear-gradient(135deg, #FF6B6B 0%, #4ECDC4 100%);
```

### Change Button Text

Edit template in `/src/App.vue`:

```html
<!-- Find this line -->
<button type="submit" class="btn btn-primary">Add Class</button>

<!-- Change to -->
<button type="submit" class="btn btn-primary">Schedule Now</button>
```

### Change App Title

Edit template in `/src/App.vue`:

```html
<!-- Find this line -->
<h1>💪 FlexZone Fitness</h1>

<!-- Change to -->
<h1>💪 Your Gym Name</h1>
```

---

## 🔍 File Structure

```
fitness/
├── src/
│   └── App.vue          ← ALL code is here! Single component
├── index.html           ← HTML entry point
├── package.json         ← Dependencies
├── vite.config.js       ← Build config
├── README.md            ← Full documentation
└── IMPLEMENTATION_GUIDE.md ← Technical details
```

---

## ⚙️ Build Commands

```bash
# Development (with hot reload)
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

---

## 🧪 Testing the Features

| Feature | How to Test |
|---------|------------|
| **Add Class** | Fill form, click Add, see class appear |
| **Validation** | Try clicking Add with empty fields - errors show |
| **Delete** | Click ✕ on a class card - class disappears |
| **Counter** | Add a class - badge number increases |
| **Empty State** | Delete all classes - friendly message appears |
| **Responsive** | Resize browser - layout adapts |
| **Date Format** | Add class - date displays as "Mon, Dec 02, 2024" |

---

## 🆘 Troubleshooting

### Port 5173 is already in use
```bash
# Kill the existing process or use a different port
npm run dev -- --port 5174
```

### Changes not showing
- Hard refresh: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows)
- Check browser console for errors: `Cmd+Option+J` (Mac) or `Ctrl+Shift+J` (Windows)

### Form not validating
- Check all 5 fields are filled
- Capacity must be a number ≥ 1
- Class and Coach names can't be just spaces

---

## 💡 Next Steps

### Want to Add More Features?

1. **Save to Browser Storage**
   - Data persists between page refreshes
   - See IMPLEMENTATION_GUIDE.md for code

2. **Add Search/Filter**
   - Find classes by coach name or type
   - Filter by date range

3. **Edit Classes**
   - Modify existing class details
   - Without deleting and re-adding

4. **Export Schedule**
   - Save as PDF or CSV
   - Share with team

See **IMPLEMENTATION_GUIDE.md** for code examples!

---

## 📚 Learn More

- [Vue 3 Documentation](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- Full guide: See **README.md**
- Code explanation: See **IMPLEMENTATION_GUIDE.md**

---

## 🎯 Feature Checklist

All requirements completed:

- ✅ Clean interface with form and schedule list
- ✅ Add classes with 5 fields (name, coach, date, time, capacity)
- ✅ Full form validation with error messages
- ✅ Delete button for each class
- ✅ Empty state message when no classes
- ✅ Auto-updating total class count
- ✅ Responsive mobile/tablet/desktop
- ✅ Real-time dynamic updates
- ✅ No external dependencies needed

---

## 🎉 You're Ready!

Start the dev server and begin scheduling classes:

```bash
npm run dev
```

Questions? Check the documentation files or Vue 3 docs.

Happy coding! 💻
