# Flutter To-Do App

A clean, feature-rich Flutter To-Do app with dark mode, color-coded tasks, SQLite persistence, date filtering, and task repeat options.

## Features

- ✅ Add tasks with title, note, date, start/end time
- 🎨 3 color themes per task (Blue, Pink, Orange)
- 🌙 Dark / Light mode toggle (persisted)
- 📅 Horizontal date picker to filter tasks by day
- 🔁 Repeat options: None, Daily, Weekly, Monthly
- ⏰ Reminder options (5–20 minutes)
- 💾 SQLite local storage (data persists between sessions)
- ✔️ Mark tasks as completed
- 🗑️ Delete individual or all tasks
- 🎞️ Smooth slide-in animations

## Project Structure

```
lib/
├── main.dart
├── controllers/
│   └── task_controller.dart      # GetX state management
├── db/
│   └── db_helper.dart            # SQLite CRUD operations
├── models/
│   └── task.dart                 # Task data model
├── services/
│   └── theme_services.dart       # Dark/light theme persistence
└── ui/
    ├── size_config.dart           # Responsive sizing helper
    ├── theme.dart                 # Colors, text styles
    ├── pages/
    │   ├── home_page.dart         # Main screen
    │   └── add_task_page.dart     # Add task form
    └── widgets/
        ├── button.dart            # Reusable button
        ├── input_field.dart       # Reusable form field
        └── task_tile.dart         # Task card widget
```

## Setup & Run

### Prerequisites
- Flutter SDK (3.x or later)
- Android/iOS emulator or physical device

### Steps

```bash
# 1. Copy the lib/ folder and pubspec.yaml into your Flutter project

# 2. Install dependencies
flutter pub get

# 3. Run the app
flutter run
```

### Create a new Flutter project from scratch

```bash
flutter create todo
cd todo
# Replace lib/ and pubspec.yaml with the files provided
flutter pub get
flutter run
```

## Dependencies

| Package | Purpose |
|---|---|
| `get` | State management & navigation |
| `get_storage` | Theme preference persistence |
| `sqflite` | Local SQLite database |
| `intl` | Date/time formatting |
| `google_fonts` | Lato font |
| `date_picker_timeline` | Horizontal date strip |
| `flutter_staggered_animations` | Slide-in task animations |
| `flutter_local_notifications` | Local push notifications |
| `timezone` + `flutter_timezone` | Notification scheduling |
