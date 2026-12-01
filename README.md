# To-Do List

A **task management** app built with **Flutter** and the **Hive** local database. Tasks are organized into categories and persist on the device â no server required.

## Key Features

- â Create, edit, and complete tasks
- ðï¸ Six task categories with images: Rest (Ø§Ø³ØªØ±Ø§Ø­Øª), Hangout (Ø¯ÙØ±ÙÙÛ), Working (Ú©Ø§Ø± Ú©Ø±Ø¯Ù), Payment (Ù¾Ø±Ø¯Ø§Ø®Øª), Work meeting (ÙØ±Ø§Ø± Ú©Ø§Ø±Û), Exercise & fun (ÙØ±Ø²Ø´ Ù ØªÙØ±ÛØ­)
- â° Time picker for scheduling
- ð¾ **Offline persistence** with Hive
- ð®ð· RTL Persian UI with the Shabnam font

## Technologies

- **Flutter / Dart**
- **hive / hive_flutter** â local database
- **hive_generator + build_runner** â adapter code generation
- **time_pickerr** â time picker

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/ToDoList.git
cd ToDoList
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

## Project Structure

```
lib/
âââ data/                 # Task, task type and enum models (Hive adapters)
âââ screens/              # Home, add-task and edit-task screens
âââ utility/              # Task category list
âââ widget/               # Task list item and type picker widgets
âââ main.dart
```
