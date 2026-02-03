# Todo App

A simple and elegant Todo application built with React and Vite.

## Features

- ✅ **Add Todos** - Create new tasks with a simple input form
- ✅ **Mark as Complete** - Toggle tasks between completed and active states
- ✅ **Delete Todos** - Remove tasks you no longer need
- ✅ **Filter Todos** - View all, active, or completed tasks
- ✅ **Count Remaining** - See how many tasks are still pending
- ✅ **Clean UI** - Modern, responsive design with smooth animations

## Tech Stack

- **React** - UI library
- **Vite** - Fast build tool and development server
- **CSS** - Regular CSS for styling (no frameworks)
- **useState** - React hook for state management

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm (comes with Node.js)

### Installation

1. Clone or download this project

2. Navigate to the project directory:
```bash
cd todo-app
```

3. Install dependencies:
```bash
npm install
```

4. Start the development server:
```bash
npm run dev
```

5. Open your browser and go to `http://localhost:5173`

## Usage

### Adding a Todo
- Type your task in the input field
- Click the "Add" button or press Enter

### Completing a Todo
- Click the checkbox next to a task to mark it as complete
- Completed tasks will have a strikethrough effect

### Deleting a Todo
- Click the "Delete" button next to any task to remove it

### Filtering Todos
- **All** - Shows all tasks
- **Active** - Shows only incomplete tasks
- **Completed** - Shows only completed tasks

### Viewing Count
- The footer displays the number of remaining (active) tasks

## Project Structure

```
todo-app/
├── src/
│   ├── App.jsx         # Main component with all logic
│   ├── App.css         # Styling for the app
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles
├── public/
├── index.html
├── package.json
└── vite.config.js
```

## Building for Production

To create a production build:

```bash
npm run build
```

The optimized files will be in the `dist` folder.

To preview the production build:

```bash
npm run preview
```

## Customization

### Changing Colors
Edit the CSS variables and gradient colors in `App.css`:
- Main gradient: `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`
- Button colors: `#667eea` (primary), `#ff6b6b` (delete)

### Modifying Features
All the todo logic is in `App.jsx`. You can easily add features like:
- Local storage persistence
- Edit existing todos
- Clear all completed todos
- Due dates
- Categories or tags

## License

This project is open source and available for anyone to use and modify.

## Author

Created as a learning project for React and Vite.
