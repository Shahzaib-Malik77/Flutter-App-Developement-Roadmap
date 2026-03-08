# 🚀 Flutter & Dart Interactive Roadmap 2024

An interactive, fully functional learning tracker built entirely in Flutter to help you master Dart programming and Flutter development. This application provides a comprehensive curriculum structured into logical sections, allowing users to track their progress natively on their devices.

---

## ✨ Key Features

- **📚 Comprehensive Curriculum**: Covers everything from Dart basics, control flow, OOP, and asynchronous programming, to deep dives into Flutter setup, layout constraints, UI widgets, styling, and material design.
- **✅ Progress Tracking**: Interactively tick off topics as you learn them. The app dynamically calculates your progress percentage per section and overall.
- **💾 Offline Persistence**: Your progress is automatically saved to your device using `shared_preferences`. You won't lose your checked topics when you restart the app.
- **📝 Personal Notes**: Need to remember a specific tip or concept about a widget? Add custom notes to any individual topic along the roadmap.
- **🔍 Quick Search**: Instantly filter and search through hundreds of topics to find exactly what you are looking for.
- **🏷️ Priority Badges**: Topics are categorized with visual badges:
  - 🔴 **Essential**: Core concepts you must know.
  - 🟡 **Important**: Highly recommended concepts.
  - 🔵 **Optional**: Good to know, but can be skipped initially.
- **🎨 Premium Dark UI**: Features a modern dark theme inspired by sleek developer tools, complete with gradient highlights, smooth animations, and a glass-like feel.

---

## 🏗️ Architecture & Technical Details

This project initially uses a consolidated architecture, demonstrating how complex interactive UIs can be built in Flutter.

- **Data Layer**:
  - `TopicItem`: Represents an individual learning item (with checked state & notes).
  - `TopicGroup`: Organizes items into sub-categories (e.g., "Collections", "Object-Oriented Programming").
  - `RoadmapSection`: The top-level category (e.g., "Dart Programming Language").
- **State Management & Storage**:
  - Traditional `StatefulWidget` combined with local caching using `SharedPreferences` to manage persistent state (saving checkmarks, notes, and search queries).
- **UI/UX**:
  - Built heavily on standard Material 3 widgets with extensive custom styling using `BoxDecoration`, `LinearGradient`, and adaptive layouts.

---

## 🛠️ Getting Started

To run this application on your local machine, follow these steps:

### Prerequisites

- Flutter SDK installed ([Install Flutter](https://docs.flutter.dev/get-started/install))
- Dart SDK installed
- An IDE (VS Code, Android Studio, etc.) configured for Flutter.

### Installation & Run

1. **Clone the repository** (if applicable):
   ```bash
   git clone <your-repository-url>
   cd Full_Flutter_Roadmap
   ```
2. **Fetch Dependencies**:
   ```bash
   flutter pub get
   ```
3. **Run the Application**:
   ```bash
   flutter run
   ```

---

## 🧭 Upcoming Enhancements & Roadmap

While the app is currently a solid tracker, here are several ways to expand it:

- Extract huge data models into separate `lib/data/` files.
- Refactor the massive `main.dart` into a cleaner folder structure (e.g., `lib/screens`, `lib/models`, `lib/widgets`).
- Implement Provider / Riverpod / BLoC for decentralized state management.
- Add Firebase or Supabase authentication to allow cross-device sync.
- Add quiz features at the end of every section.

---

<div align="center">
  <b>Built with ❤️ using Flutter & Dart</b>
</div>
