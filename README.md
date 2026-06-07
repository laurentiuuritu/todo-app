# Todo App - Local Storage Task Manager

A beautiful, fully-functional todo list application with persistent local storage. Built with React and Vite.

## ✨ Features

- ✅ **Add, Edit, Delete Tasks** - Full CRUD functionality
- ✅ **Local Storage** - Todos persist across browser sessions
- ✅ **Filter Tasks** - View All, Active, or Completed tasks
- ✅ **Task Statistics** - Track total, active, completed, and progress
- ✅ **Mark Complete** - Check off completed tasks
- ✅ **Task Timestamps** - See when each task was created
- ✅ **Responsive Design** - Works on desktop, tablet, and mobile
- ✅ **Beautiful UI** - Modern gradient design with smooth animations
- ✅ **Accessibility** - ARIA labels, keyboard navigation support
- ✅ **Reduced Motion** - Respects user's motion preferences

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
src/
├── App.jsx                 # Main app component with state management
├── main.jsx                # React entry point
├── components/
│   ├── TodoInput.jsx       # Input form for adding tasks
│   ├── TodoList.jsx        # Container for all todos
│   ├── TodoItem.jsx        # Individual task component
│   └── TodoStats.jsx       # Statistics display
└── styles/
    └── global.css          # All styling

index.html                  # HTML entry point
vite.config.js             # Vite configuration
package.json               # Dependencies
```

## 💾 Local Storage

Todos are automatically saved to browser's local storage under the key `todos`. The data persists even after closing the browser.

```javascript
// Data structure
[
  {
    id: 1623456789,
    text: "Sample task",
    completed: false,
    createdAt: "2024-01-15T10:30:00Z"
  }
]
```

## 🎨 Features in Detail

### Add Todo
- Type task in input field
- Click "Add" button or press Enter
- Auto-focus returns to input

### Edit Todo
- Click the ✏️ edit icon
- Modify text inline
- Press Enter or click ✓ to save
- Press Escape or click ✕ to cancel

### Complete Todo
- Check the checkbox
- Task gets strikethrough styling
- Completion status saved immediately

### Delete Todo
- Click the 🗑️ delete icon
- Task removed permanently

### Filter Tasks
- **All** - Show all tasks
- **Active** - Show only incomplete tasks
- **Completed** - Show only completed tasks

### Clear Completed
- Click "Clear Completed" button
- Removes all finished tasks at once

### Statistics
- **Total Tasks** - Count of all tasks
- **Active** - Incomplete tasks
- **Completed** - Finished tasks
- **Progress** - Completion percentage

## 🎯 Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Enter | Add new task (from input) / Save edit |
| Escape | Cancel edit |
| Tab | Navigate between buttons |

## 📱 Responsive Breakpoints

- Desktop (600px+) - Full layout
- Tablet/Mobile (<600px) - Optimized layout

## ♿ Accessibility

- Semantic HTML structure
- ARIA labels for icons
- Keyboard navigation support
- Focus indicators
- Color contrast compliance
- Respects `prefers-reduced-motion`

## 🎨 Color Scheme

- **Primary Gradient**: #667eea → #764ba2 (Purple)
- **Accent**: Lighter shades for hover states
- **Background**: White with subtle shadows
- **Text**: Dark gray (#333) for contrast

## 📦 Dependencies

- React 18.2.0
- Vite 5.0.8
- No external UI library - pure CSS

## 🚀 Deployment

### Vercel
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
# Upload dist/ folder to Netlify
```

### GitHub Pages
```bash
npm run build
# Push dist/ to gh-pages branch
```

## 💡 Future Enhancements

- Categories/Tags for tasks
- Due dates and reminders
- Priority levels
- Dark mode toggle
- Export/Import tasks
- Cloud sync
- Recurring tasks
- Subtasks support

## 📝 License

Open source - feel free to use and modify
