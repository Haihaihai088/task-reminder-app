# Task Reminder App

A fully offline, single-file personal task management and calendar web application. Double-click `index.html` to use — no server, no installation, no internet required.

## Features

### Task Management
- **CRUD operations**: Create, edit, delete, and mark tasks as complete
- **Rich task properties**: Title, description, date/time, priority (high/medium/low), category (work/personal/health/other)
- **Quick-add panel**: Rapidly add tasks from the sidebar

### Organization & Filtering
- **Filter views**: All, Today, Upcoming, Completed
- **Real-time search**: Search by title, description, or category
- **Smart sorting**: Incomplete first, then by due date and priority

### Calendar View
- **Monthly grid**: Visual calendar with color-coded task dots
- **Date selection**: Click any date to view, add, or edit tasks for that day
- **Month navigation**: Browse past and future months

### Chat Record Import
- **Drag & drop**: Drop `.txt` chat export files to auto-extract events
- **Paste text**: Manually paste chat records into the text area
- **Smart parsing**: Automatically detects timestamps in multiple formats:
  - ISO (`2024-01-15 14:30:28`)
  - US (`01/15/2024 14:30`)
  - Chinese (`2024年1月15日 14:30`)
  - Bracketed (`[2024-01-15 14:30:28]`)
  - Relative (`today 14:30`, `tomorrow 09:00`)
- **Event recognition**: Identifies meeting, deadline, appointment keywords
- **Batch import**: Preview parsed items, check/uncheck, and import in one click

### Alarm & Notification System
- **Browser notifications**: Uses the Web Notification API
- **In-app visual alerts**: Alert cards appear when tasks are due
- **Sound alerts**: Web Audio API generated beeps (no audio files needed)
- **Customizable reminders**: 5, 10, 15, 30, or 60 minutes before due time
- **Active alarms panel**: Shows tasks currently within the reminder window

### Statistics
- Real-time counters for total, completed, and pending tasks
- Today's task count badge in the header

### Live Clock
- Real-time clock (HH:MM:SS) and date display, updated every second

## How to Use

1. **Open the app**: Double-click `index.html` to open in any modern browser
2. **Add a task**: Click "+ Add New Task" or use the quick-add panel
3. **Filter tasks**: Use the All/Today/Upcoming/Completed filter buttons
4. **Search**: Type in the search box to find specific tasks
5. **Switch views**: Use the tabs to switch between List, Calendar, and Import views
6. **Calendar**: Click dates on the calendar to see and add tasks for that day
7. **Import chat**: Drop a `.txt` file or paste chat text to extract events

## Data Storage

All data is stored in your browser's `localStorage`. No data is ever sent to any server. Your tasks persist even after closing and reopening the browser.

| Storage Key | Content |
|---|---|
| `taskreminder_tasks` | All task data (JSON array) |
| `taskreminder_settings` | User preferences |

## Project Structure

```
task-reminder-app/
├── index.html        # Single-file application (all CSS/JS inline)
├── tutorial_zh.md    # Chinese usage tutorial
├── README.md         # This file
└── .gitignore
```

## Browser Support

Works in all modern browsers: Chrome, Edge, Firefox, Safari.

Browser notifications require granting permission on first use.

## License

MIT
