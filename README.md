# 💪 FlexZone Fitness - Class Scheduler

A modern, interactive Vue.js web application for managing fitness class sessions. Built as a prototype for FlexZone Fitness to digitize their class scheduling process.

## 🎯 Overview

FlexZone Fitness Class Scheduler is a single-page application that allows fitness staff to easily create, view, and manage group workout sessions. With a clean, intuitive interface and real-time updates, instructors can manage their schedule without complex integrations.

**Live URL:** `http://localhost:5173/`

## ✨ Key Features

### 1. **Add Class Form**
- Form with five key fields:
  - **Class Name** - Type of workout (e.g., Yoga, Pilates, Spinning)
  - **Coach Name** - Instructor leading the session
  - **Date** - Calendar date picker
  - **Time** - Time picker
  - **Capacity** - Maximum participant count
- Real-time form validation with error messages
- Prevents submission of incomplete or invalid data
- Form resets automatically after successful submission

### 2. **Dynamic Schedule List**
- Real-time display of all scheduled classes
- Clean card-based layout for each session
- Shows all key information:
  - Class name and coach
  - Date (formatted as "Mon, Dec 02, 2025")
  - Time
  - Capacity
- Hover effects for better interactivity
- Delete button for quick session removal

### 3. **Empty State Handling**
- Friendly message when no classes are scheduled
- Encourages users to add their first class
- Provides clear guidance

### 4. **Session Counter**
- Computed badge showing total number of scheduled classes
- Updates automatically when classes are added or removed
- Located in the schedule section header

### 5. **Responsive Design**
- **Desktop Layout** (1200px+) - Two-column grid layout
- **Tablet Layout** (768px-1199px) - Single column stacked layout
- **Mobile Layout** (<768px) - Optimized touch-friendly interface
- Works seamlessly across all screen sizes

### 6. **Delete Functionality**
- Quick delete button (✕) on each class card
- Removes the correct session from the list
- Triggers immediate UI update and counter recalculation

## 🏗️ Technical Implementation

### Technology Stack
- **Framework**: Vue 3 (Composition API with `<script setup>`)
- **Build Tool**: Vite
- **Styling**: Scoped CSS with modern features
- **State Management**: Vue Reactivity API

### Core Vue Concepts Used
1. **v-model** - Two-way data binding on form inputs
2. **v-if / v-else** - Conditional rendering for empty states and validation errors
3. **v-for** - Dynamic class list rendering
4. **@submit.prevent** - Form submission handling
5. **@click** - Event handling for delete buttons
6. **computed()** - Reactive total class counter
7. **ref()** - Reactive data management
8. **:key** - Proper list item identification

### Data Structure
```javascript
{
  id: Number,           // Unique identifier
  name: String,         // Class name
  coach: String,        // Coach/instructor name
  date: String,         // YYYY-MM-DD format
  time: String,         // HH:MM format
  capacity: Number      // Max participants
}
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation
```bash
# Navigate to project directory
cd fitness

# Install dependencies
npm install
```

### Development
```bash
# Start development server
npm run dev
```
The app will be available at `http://localhost:5173/`

### Build for Production
```bash
# Create optimized production build
npm run build

# Preview production build
npm run preview
```

## 📋 Form Validation Rules

All validation occurs in real-time and prevents form submission:

| Field | Rules | Error Message |
|-------|-------|---------------|
| Class Name | Non-empty string | "Class name is required" |
| Coach Name | Non-empty string | "Coach name is required" |
| Date | Valid date selected | "Date is required" |
| Time | Valid time selected | "Time is required" |
| Capacity | Number ≥ 1 | "Capacity must be at least 1" |

## 🎨 Design Features

### Color Scheme
- **Primary Gradient**: `#667eea` → `#764ba2` (Purple)
- **Background**: White cards on gradient background
- **Accents**: Error red (`#e74c3c`), Success purple
- **Text**: Dark gray (`#333`) on light backgrounds

### Layout Grid
- Maximum width: 1000px
- Desktop: 2-column layout (50/50 split)
- Tablet/Mobile: Single column stacked

### Interactive Elements
- Smooth transitions on all interactive elements
- Hover effects on cards and buttons
- Focus states for accessibility
- Delete button transforms on hover

## 💾 Data Storage

Currently, all data is stored **locally in the browser** using Vue's reactive state. This means:
- ✅ Data persists during the current session
- ❌ Data is cleared when the page is refreshed
- ❌ Data is not shared between devices

**Future Enhancement**: The app is designed to easily integrate localStorage or a backend API for persistent data storage.

## 🔧 Stretch Goals / Future Enhancements

The following features can be easily added:

### 1. **localStorage Integration**
```javascript
// Save to localStorage
localStorage.setItem('classes', JSON.stringify(classes.value))

// Load from localStorage
classes.value = JSON.parse(localStorage.getItem('classes') || '[]')
```

### 2. **Next Upcoming Session**
- Computed property to find the next class chronologically
- Display prominently in a "Featured Class" section

### 3. **Search & Filter**
- Search bar to filter by coach name or class type
- Filter buttons for quick filtering
- Real-time filtering as user types

### 4. **Animations**
- Vue transitions for adding/removing classes
- Fade-in effects on new cards
- Smooth slide-out animation on delete

### 5. **Edit Functionality**
- Allow users to modify existing class details
- Modal dialog for editing
- Update without deleting and re-creating

### 6. **Advanced Features**
- Class categories/types filtering
- Time slot conflict detection
- Capacity warnings when multiple classes at same time
- Export schedule as PDF/CSV
- Dark mode toggle

## 📱 Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🐛 Testing Checklist

- [x] Form validation prevents empty submissions
- [x] All fields required for successful submission
- [x] Classes display dynamically in the list
- [x] Delete button removes correct class
- [x] Counter updates automatically
- [x] Empty state displays when no classes exist
- [x] Responsive layout works on all screen sizes
- [x] Form resets after successful submission
- [x] Date formatting displays correctly
- [x] No console errors or warnings

## 📚 Project Structure

```
fitness/
├── src/
│   ├── App.vue           # Main application component
│   ├── main.js           # Vue app entry point
│   ├── style.css         # Global styles
│   ├── assets/
│   │   └── vue.svg
│   └── components/
│       └── HelloWorld.vue
├── public/
│   └── vite.svg
├── index.html            # HTML entry point
├── package.json          # Dependencies
├── vite.config.js        # Vite configuration
└── README.md             # This file
```

## 📝 Notes for Future Development

1. **Backend Integration**: When ready, replace the local `classes` ref with API calls (fetch/axios)
2. **State Management**: For larger apps, consider Pinia or Vuex
3. **Component Extraction**: The form and list could be split into separate reusable components
4. **Testing**: Add unit tests with Vitest and E2E tests with Playwright
5. **Styling**: Consider moving to SCSS or CSS-in-JS for larger projects

## 📖 Vue 3 Resources

- [Vue 3 Documentation](https://vuejs.org/)
- [Vite Documentation](https://vitejs.dev/)
- [Composition API Guide](https://vuejs.org/guide/extras/composition-api-faq.html)

## 🙋 Support

For questions or issues related to this project, please refer to the Vue 3 and Vite documentation or contact the development team.

---

**Created for**: FlexZone Fitness  
**Module**: Frontend Web Development - Exercise 04  
**Date**: December 2024  
**Status**: ✅ Complete & Ready for Deployment
