# mobile-expense-tracker

# 📱 Flutter Mobile Expense Tracker

A lightweight, clean mobile expense tracker built with **Flutter** and **Dart** demonstrating structured data modeling, reactive state management, and persistent local device storage.

## ✨ Features
- **Add & Delete Expenses:** Quickly log expenses with a title, amount, category, and timestamp.
- **Category Filtering:** Filter transactions dynamically (`All`, `Food`, `Travel`, `Bills`, `Other`).
- **Real-Time Total Calculation:** Automatically updates total spending based on the active filter.
- **Local Persistence:** Data is serialized to JSON and saved locally using `shared_preferences`, keeping records intact across app restarts.

## 🏗️ Architecture & Tech Stack
- **Framework:** Flutter (Material 3)
- **Language:** Dart
- **State Management:** `ChangeNotifier` + `ListenableBuilder`
- **Local Storage:** `shared_preferences` with custom `toJson()` / `fromJson()` data modeling

### Folder Structure
```text
lib/
├── models/
│   └── expense.dart          # Expense data schema & JSON serialization
├── providers/
│   └── expense_provider.dart # Business logic, filtering & local storage sync
├── screens/
│   └── home_screen.dart      # Reactive UI, summary card & add-expense modal
└── main.dart                 # App entry point
```

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd flutter-expense-tracker
   ```

2. **Install dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

## 📸 Screenshots
<img width="610" height="1200" alt="expense tracker app git" src="https://github.com/user-attachments/assets/47301d53-da44-42dc-b961-80ae33ab8983" />


