# Todo App

A modern, feature-rich todo application built with React and TailwindCSS. This app helps you stay organized and productive with a clean, intuitive interface and powerful task management features.

## ✨ Features

### Core Functionality
- ✅ **Add, Edit, Delete Tasks** - Full CRUD operations for task management
- ✅ **Mark Tasks as Completed/Pending** - Toggle task completion status
- ✅ **Priority Levels** - Set Low, Medium, or High priority for tasks
- ✅ **Due Dates** - Add due dates with overdue detection
- ✅ **Filter Tasks** - Filter by status (All, Completed, Pending, Overdue)
- ✅ **Search Tasks** - Search by title or description
- ✅ **LocalStorage Persistence** - Data persists after browser refresh
- ✅ **Task Statistics** - View total, completed, pending, and overdue task counts

### UI/UX Features
- 🎨 **Minimalist Design** - Clean, modern interface with TailwindCSS
- 📱 **Responsive Layout** - Works perfectly on mobile and desktop
- ✨ **Smooth Animations** - Beautiful transitions and hover effects
- 🃏 **Card Layout** - Tasks displayed in elegant cards
- 🎯 **Progress Tracking** - Visual progress bar and completion percentage
- 🔍 **Real-time Search** - Instant search results as you type

## 🚀 Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Clone or download the project**
   ```bash
   # If you have git, you can clone the repository
   git clone <repository-url>
   cd todo-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000` to view the application.

### Build for Production

To create a production build:

```bash
npm run build
```

The build files will be created in the `build` folder and can be deployed to any static hosting service.

## 📁 Project Structure

```
src/
├── components/           # Reusable React components
│   ├── TaskCard.js      # Individual task display component
│   ├── TaskForm.js      # Add/Edit task form
│   ├── TaskList.js      # List of tasks container
│   ├── FilterBar.js     # Task filtering controls
│   ├── SearchBar.js     # Search input component
│   └── Stats.js         # Task statistics display
├── App.js               # Main application component
├── index.js             # Application entry point
└── index.css            # Global styles and TailwindCSS imports
```

## 🛠️ Technologies Used

- **React 18** - Modern React with hooks
- **TailwindCSS** - Utility-first CSS framework
- **Lucide React** - Beautiful, customizable icons
- **LocalStorage API** - Client-side data persistence
- **CSS Animations** - Smooth transitions and effects

## 📱 Features in Detail

### Task Management
- **Add Tasks**: Click "Add New Task" to create a new task with title, description, priority, and due date
- **Edit Tasks**: Click the edit icon on any task to modify its details
- **Delete Tasks**: Click the delete icon and confirm to remove a task
- **Complete Tasks**: Click the circle icon to mark tasks as completed

### Priority System
- **Low Priority** 🟢 - Green indicator for low-priority tasks
- **Medium Priority** 🟡 - Yellow indicator for medium-priority tasks  
- **High Priority** 🔴 - Red indicator for high-priority tasks

### Filtering & Search
- **Filter by Status**: Use the filter buttons to show All, Pending, Completed, or Overdue tasks
- **Search**: Type in the search bar to find tasks by title or description
- **Real-time Updates**: Filters and search update instantly as you type

### Data Persistence
- All tasks are automatically saved to your browser's LocalStorage
- Data persists between browser sessions
- No server required - everything runs locally

## 🎨 Customization

### Styling
The app uses TailwindCSS for styling. You can customize the appearance by modifying:
- `tailwind.config.js` - TailwindCSS configuration
- `src/index.css` - Global styles and custom CSS
- Component files - Individual component styling

### Adding New Features
The modular component structure makes it easy to add new features:
- Create new components in the `src/components/` directory
- Import and use them in `App.js`
- Follow the existing patterns for state management and styling

## 🐛 Troubleshooting

### Common Issues

1. **Port already in use**
   ```bash
   # Kill the process using port 3000
   npx kill-port 3000
   # Or start on a different port
   npm start -- --port 3001
   ```

2. **Dependencies not installing**
   ```bash
   # Clear npm cache and reinstall
   npm cache clean --force
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **Build errors**
   ```bash
   # Make sure all dependencies are installed
   npm install
   # Try building again
   npm run build
   ```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

If you encounter any issues or have questions, please open an issue in the repository.

---

**Happy Task Managing! 🎉**
