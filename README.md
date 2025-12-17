<div align="center">

# 💰 Premium Expense Tracker

### *Manage Your Finances with Elegance*

[![Flutter](https://img.shields.io/badge/Flutter-3.9.0+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.0+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](CONTRIBUTING.md)

**A beautiful, feature-rich expense tracker built with Flutter**  
*Track expenses • Manage budgets • Analyze spending • Stay organized*

[Features](#-features) • [Screenshots](#-screenshots) • [Getting Started](#-getting-started) • [Tech Stack](#-tech-stack) • [Contributing](#-contributing)

</div>

---

## 🌟 Overview

Premium Expense Tracker is a comprehensive mobile application designed to help you take control of your finances. Built with Flutter and featuring a stunning UI, this app combines powerful expense tracking with budget management, analytics, and productivity tools - all while keeping your data private and secure on your device.

### Why Choose This App?

- 🎨 **Beautiful Design** - Modern Material Design 3 with smooth animations
- 🔒 **Privacy First** - All data stored locally, no cloud dependencies
- 📊 **Powerful Analytics** - Visual insights into your spending patterns
- 🌍 **Multi-Currency** - Support for 9 major currencies including PKR, USD, EUR
- ⚡ **Fast & Responsive** - Built with performance in mind
- 🎯 **Feature Complete** - Everything you need in one app

---

## ✨ Features

### 💸 Transaction Management
- ✅ **Income & Expense Tracking** - Record all your financial transactions with ease
- ✅ **16 Predefined Categories** - Food, Transport, Shopping, Entertainment, Bills, Health, Education, Travel, Gifts, and more
- ✅ **Custom Categories** - Create unlimited custom categories with personalized icons and colors
- ✅ **Transaction Notes** - Add detailed descriptions to any transaction
- ✅ **Date & Time Tracking** - Full timestamp for every transaction
- ✅ **Swipe Actions** - Quick edit and delete with intuitive swipe gestures
- ✅ **Search & Filter** - Find transactions quickly with advanced filtering

### 📊 Analytics & Reports
- 📈 **Visual Charts** - Beautiful pie charts showing expense breakdown by category
- 📅 **Period Selection** - View data by Week, Month, or Year
- 🎯 **Category Analysis** - Detailed spending patterns for each category
- 💹 **Income vs Expense** - Track your financial health over time
- 📤 **Export to Excel** - Export transactions as CSV with built-in share functionality
- 🔍 **Spending Insights** - Identify trends and optimize your budget

### 🎯 Budget Management
- 💰 **Category Budgets** - Set spending limits for individual categories
- 🚨 **Budget Alerts** - Visual warnings when approaching limits
- 📊 **Progress Tracking** - Real-time visual indicators for budget usage
- 🎨 **Color-Coded Status** - Instantly see budget health at a glance

### ✅ Todo List & Productivity
- 📝 **Task Management** - Keep track of financial tasks and reminders
- 🎯 **Priority Levels** - Organize tasks by High, Medium, or Low priority
- 📅 **Due Dates** - Set deadlines and never miss important tasks
- ⚠️ **Overdue Alerts** - Visual indicators for overdue tasks
- ✔️ **Quick Actions** - Mark tasks complete with a single tap

### 🎨 Premium UI/UX
- 🌓 **Dark & Light Themes** - Automatic theme switching for comfortable viewing
- 🌈 **Vibrant Gradients** - Modern, eye-catching design throughout
- ✨ **Smooth Animations** - Polished transitions and micro-interactions
- 📱 **Material Design 3** - Following the latest design guidelines
- 🔄 **Pull-to-Refresh** - Refresh data with a simple pull gesture
- 🎭 **Custom Icons** - Beautiful iconography for better visual communication

### 💾 Data & Privacy
- 🔐 **Local Storage** - All data stored securely using SharedPreferences
- 🚫 **No Cloud Dependencies** - Works completely offline
- 📦 **Data Export** - Export and backup your data anytime
- 🛡️ **Privacy First** - Your financial data never leaves your device
- 🔄 **Data Import** - Restore from previous backups

### 🌍 Multi-Currency Support
- 💱 **9 Currencies** - PKR 🇵🇰, USD 🇺🇸, EUR 🇪🇺, GBP 🇬🇧, INR 🇮🇳, JPY 🇯🇵, CNY 🇨🇳, AUD 🇦🇺, CAD 🇨🇦
- 🎯 **Default: PKR** - Pakistani Rupee set as default currency
- 🔄 **Easy Switching** - Change currency anytime in settings
- 💰 **Proper Formatting** - Locale-aware currency formatting

---

## 📱 Screenshots

> **Note:** Add your app screenshots here to showcase the beautiful UI

<div align="center">

| Home Screen | Transactions | Analytics |
|:-----------:|:------------:|:---------:|
| ![Home](screenshots/home.png) | ![Transactions](screenshots/transactions.png) | ![Analytics](screenshots/analytics.png) |

| Add Transaction | Todos | Settings |
|:---------------:|:-----:|:--------:|
| ![Add](screenshots/add.png) | ![Todos](screenshots/todos.png) | ![Settings](screenshots/settings.png) |

</div>

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Flutter SDK** (3.9.0 or higher) - [Install Flutter](https://flutter.dev/docs/get-started/install)
- **Dart SDK** (3.0 or higher) - Comes with Flutter
- **Android Studio** or **VS Code** - [Download](https://developer.android.com/studio) | [Download](https://code.visualstudio.com/)
- **Android Emulator** or **Physical Device** for testing

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/expense-tracker.git
   cd mobile_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Verify Flutter installation**
   ```bash
   flutter doctor
   ```

4. **Run the app**
   ```bash
   # Run on connected device/emulator
   flutter run
   
   # Run in release mode for better performance
   flutter run --release
   ```

### Building for Production

#### Android APK
```bash
flutter build apk --release
```

#### Android App Bundle (for Play Store)
```bash
flutter build appbundle --release
```

#### iOS (requires macOS)
```bash
flutter build ios --release
```

---

## 🏗️ Project Structure

```
lib/
├── 📄 main.dart                          # App entry point & navigation setup
│
├── 📁 models/                            # Data models
│   ├── transaction_model.dart           # Transaction data structure
│   ├── category_model.dart              # Category data structure
│   ├── budget_model.dart                # Budget data structure
│   ├── todo_model.dart                  # Todo task data structure
│   └── recurring_transaction_model.dart # Recurring transaction structure
│
├── 📁 providers/                         # State management (Provider pattern)
│   ├── transaction_provider.dart        # Transaction state & business logic
│   ├── category_provider.dart           # Category state & management
│   ├── budget_provider.dart             # Budget state & calculations
│   ├── todo_provider.dart               # Todo state & management
│   └── settings_provider.dart           # App settings & preferences
│
├── 📁 services/                          # Business logic & services
│   └── storage_service.dart             # SharedPreferences wrapper & data persistence
│
├── 📁 screens/                           # UI screens
│   ├── home_screen.dart                 # Dashboard with overview
│   ├── add_transaction_screen.dart      # Add/Edit transaction form
│   ├── transactions_screen.dart         # Transaction list with filters
│   ├── analytics_screen.dart            # Charts & spending reports
│   ├── todo_screen.dart                 # Todo list management
│   └── settings_screen.dart             # App settings & preferences
│
├── 📁 widgets/                           # Reusable UI components
│   ├── balance_card.dart                # Balance display card
│   ├── stat_card.dart                   # Statistics card widget
│   ├── transaction_item.dart            # Transaction list item
│   ├── category_icon.dart               # Category icon widget
│   └── empty_state.dart                 # Empty state placeholder
│
├── 📁 theme/                             # App styling & theming
│   ├── app_theme.dart                   # Theme configuration
│   └── colors.dart                      # Color palette
│
├── 📁 utils/                             # Helper utilities
│   ├── constants.dart                   # App constants
│   ├── date_helper.dart                 # Date formatting utilities
│   └── currency_formatter.dart          # Currency formatting
│
└── 📁 routes/                            # Navigation
    └── app_routes.dart                  # Route definitions
```

---

## 🛠️ Tech Stack

### Core Framework
- **[Flutter](https://flutter.dev)** - Google's UI toolkit for building natively compiled applications
- **[Dart](https://dart.dev)** - Programming language optimized for building mobile apps

### State Management
- **[Provider](https://pub.dev/packages/provider)** ^6.1.1 - Recommended state management solution

### Data Persistence
- **[SharedPreferences](https://pub.dev/packages/shared_preferences)** ^2.2.2 - Local key-value storage
- **[Path Provider](https://pub.dev/packages/path_provider)** ^2.1.2 - File system path access

### UI Components & Visualization
- **[FL Chart](https://pub.dev/packages/fl_chart)** ^0.66.0 - Beautiful and highly customizable charts
- **[Flutter Slidable](https://pub.dev/packages/flutter_slidable)** ^3.0.1 - Swipe actions for list items
- **[Table Calendar](https://pub.dev/packages/table_calendar)** ^3.0.9 - Customizable calendar widget
- **[Flutter ColorPicker](https://pub.dev/packages/flutter_colorpicker)** ^1.0.3 - Color selection widget

### Utilities
- **[Intl](https://pub.dev/packages/intl)** ^0.19.0 - Internationalization and date formatting
- **[UUID](https://pub.dev/packages/uuid)** ^4.3.3 - Unique identifier generation
- **[CSV](https://pub.dev/packages/csv)** ^6.0.0 - CSV file generation for exports
- **[Share Plus](https://pub.dev/packages/share_plus)** ^10.1.2 - Native sharing functionality

### Development
- **[Flutter Lints](https://pub.dev/packages/flutter_lints)** ^5.0.0 - Recommended lints for Flutter apps

---

## 📖 Usage Guide

### Adding a Transaction

1. Tap the **floating action button** (+ icon) on the home screen
2. Select transaction type: **Income** or **Expense**
3. Enter the **amount**
4. Choose a **category** from the list or create a new one
5. Select **date and time** (defaults to current)
6. Add optional **notes** for reference
7. Tap **"Add Transaction"** to save

### Managing Categories

1. Go to **Settings** → **Manage Categories**
2. View all predefined and custom categories
3. Tap **"Add Category"** to create a new one
4. Choose an **icon** and **color**
5. Enter category **name**
6. Save and start using it in transactions

### Setting Up Budgets

1. Navigate to **Settings** → **Budget Management**
2. Select a **category** to set a budget for
3. Enter the **budget amount**
4. Choose the **time period** (monthly/weekly)
5. Save and track your spending against the budget

### Viewing Analytics

1. Navigate to the **Analytics** tab
2. Select time period: **Week**, **Month**, or **Year**
3. View the **pie chart** showing expense distribution
4. Scroll down to see **category-wise breakdown**
5. Compare **income vs expenses** for the period

### Exporting Data

1. Go to the **Settings** tab
2. Scroll to **Data Management** section
3. Tap **"Export to Excel"**
4. CSV file is automatically generated
5. **Share** via WhatsApp, Email, Google Drive, or any app
6. Save the file for backup or analysis

### Managing Todos

1. Navigate to the **Todos** tab
2. Tap **"Add Todo"** button
3. Enter task **title** and optional **description**
4. Set **priority** (High/Medium/Low)
5. Choose a **due date**
6. Save and track your financial tasks

---

## 🎨 Customization

### Changing Theme
```dart
// The app automatically uses system theme preference
// To manually change, go to Settings → Appearance → Toggle Dark Mode
```

### Adding New Categories
```dart
// Categories are managed through the UI
// Settings → Manage Categories → Add Category
// Choose from 50+ icons and unlimited colors
```

### Changing Default Currency
```dart
// Settings → Currency → Select your preferred currency
// Supports: PKR, USD, EUR, GBP, INR, JPY, CNY, AUD, CAD
```

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

### How to Contribute

1. **Fork** the project
2. **Create** your feature branch
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit** your changes
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push** to the branch
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open** a Pull Request

### Development Guidelines

- Follow the existing code style and structure
- Write meaningful commit messages
- Add comments for complex logic
- Test your changes thoroughly
- Update documentation as needed

---

## 🐛 Bug Reports & Feature Requests

Found a bug or have a feature request? Please open an issue on GitHub with:

- **Bug Reports**: Detailed description, steps to reproduce, expected vs actual behavior
- **Feature Requests**: Clear description of the feature and why it would be useful

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 Premium Expense Tracker

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🗺️ Roadmap

### Version 2.0 (Planned)
- [ ] 🔄 **Recurring Transactions** - Automatic transaction creation
- [ ] 🔔 **Push Notifications** - Budget alerts and reminders
- [ ] 📄 **PDF Export** - Generate detailed PDF reports
- [ ] 🏠 **Home Screen Widgets** - Quick access to balance and recent transactions
- [ ] 🔐 **Biometric Authentication** - Fingerprint/Face ID security
- [ ] 📊 **Advanced Analytics** - Trends, predictions, and insights
- [ ] 🌐 **Cloud Sync** - Optional cloud backup (encrypted)
- [ ] 📸 **Receipt Scanner** - OCR for automatic transaction entry
- [ ] 💳 **Multiple Accounts** - Track different bank accounts/wallets
- [ ] 🎯 **Financial Goals** - Set and track savings goals

### Version 2.1 (Future)
- [ ] 🤝 **Shared Budgets** - Family/group expense tracking
- [ ] 📈 **Investment Tracking** - Monitor stocks and crypto
- [ ] 🏦 **Bank Integration** - Automatic transaction import
- [ ] 🌍 **Multi-language Support** - Localization for global users

---

## 📞 Support

Need help? Have questions?

- 📧 **Email**: support@expensetracker.com
- 💬 **Discussions**: [GitHub Discussions](https://github.com/yourusername/expense-tracker/discussions)
- 🐛 **Issues**: [GitHub Issues](https://github.com/yourusername/expense-tracker/issues)

---

## 🙏 Acknowledgments

- **Flutter Team** - For the amazing framework
- **Material Design** - For design guidelines and inspiration
- **Open Source Community** - For the incredible packages and tools
- **Contributors** - Thank you to everyone who has contributed to this project

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/expense-tracker?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/expense-tracker?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/yourusername/expense-tracker?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/expense-tracker)
![GitHub pull requests](https://img.shields.io/github/issues-pr/yourusername/expense-tracker)

---

<div align="center">

### ⭐ Star this repo if you find it helpful!

**Made with ❤️ using Flutter**

*Helping you take control of your finances, one transaction at a time.*

[⬆ Back to Top](#-premium-expense-tracker)

</div>
