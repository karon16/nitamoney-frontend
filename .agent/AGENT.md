# Project LikelPay: Flutter Frontend Standards

## 🎯 Architectural Pattern: Features-First MVVM
This project follows a feature-layered architecture. Each feature is self-contained, promoting high cohesion and low coupling.

## 📁 Project Structure
lib/
├── core/                 # App-wide utilities, theme, and shared services
│   ├── network/          # Supabase & API clients
│   ├── storage/          # SQLite (Drift) configuration
│   └── theme/            # Global UI styling
├── shared/               # Reusable widgets (LikelButton, LikelInput)
└── features/             # Business domains
    ├── auth/             # Authentication feature
    │   ├── data/         # Repositories & DTOs
    │   ├── models/       # Entity definitions
    │   ├── view_models/  # Logic & State (Riverpod/Provider)
    │   └── views/        # UI Components (Screens & Widgets)
    ├── tontines/         # Mutual savings feature
    │   ├── data/
    │   ├── models/
    │   ├── view_models/
    │   └── views/
    └── solo_savings/     # Personal pockets feature
        ├── data/
        ├── models/
        ├── view_models/
        └── views/

## 🛠 Tech Stack & State Management
- **State Management:** Riverpod (Highly recommended for MVVM in Flutter)
- **Local DB:** SQLite (via Drift) for relational offline-first support.
- **Routing:** GoRouter (Declarative, defined per feature).

## ⚖️ Development Standards
- **View-ViewModel Separation:** Views MUST NOT contain business logic. They only listen to ViewModels.
- **Dependency Injection:** Use Riverpod providers to inject Repositories into ViewModels.
- **Repository Pattern:** All data fetching (SQLite or Supabase) must pass through a Repository.
- **Offline-First Priority:** ViewModels should first request data from the local Repository (SQLite).

## 🌍 DRC Market Constraints
- **Localization:** All strings must use `AppLocalizations` (French, Lingala, Swahili).
- **Network Resilience:** Implement a `SyncQueue` for all write operations performed offline.