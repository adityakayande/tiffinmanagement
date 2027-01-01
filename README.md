# Tiffin Manager

An Android application foundation for managing the day-to-day records of a tiffin or mess service. The project was developed as a reusable base and adapted to different operator requirements.

## Overview

Tiffin Manager brings customer records, meal-absence tracking and payment follow-up into one Android app. It is intended to reduce manual record-keeping for small food-service operators.

## Features

- **Customer management** — create, view, update and remove customer records.
- **Payment tracking** — maintain monthly payment entries, record amounts due and paid, and view payment history.
- **Billing-cycle support** — calculate customer billing periods from their joining date.
- **Meal-absence tracking** — record missed lunch or dinner slots and use absence data in billing calculations.
- **Due reminders** — prepare and share payment-due messages with customers.
- **Data backup and restore** — export/import a JSON backup locally and support Google Drive backup/restore.

> This repository contains the reusable application foundation. Individual customer deployments were adapted separately to match each operator's workflow; not every customer-specific change is necessarily represented in this repository.

## App Screenshots

The following screenshots show the main customer and billing workflows in the Android app.

| Home screen | Add customer |
|---|---|
| ![Home screen](docs/screenshots/home-screen.webp.png) | ![Add customer](docs/screenshots/add-customer.webp.png) |

| Customer list | Customer details |
|---|---|
| ![Customer list](docs/screenshots/customer-list.webp.png) | ![Customer details](docs/screenshots/customer-details.webp.png) |

| Payment history | Billing details |
|---|---|
| ![Payment history](docs/screenshots/payment-history.webp.png) | ![Billing details](docs/screenshots/billing-details.webp.png) |

| Backup and restore |
|---|
| ![Backup options](docs/screenshots/backup-options.webp.png) |

## Technology

- Kotlin
- Android SDK (compile/target SDK 34)
- AndroidX, Material Components
- Room for local persistence
- ViewModel, LiveData and Kotlin Coroutines/Flow
- Google Sign-In and Google Drive API integration
- Gradle

## Architecture

The source is organized by responsibility:

```text
app/src/main/java/com/example/tiffin/
├── data/          # Room database, entities, DAOs and backup utilities
├── domain/        # Billing-cycle and payment calculations
├── repository/    # Data access coordination
├── ui/            # Activities, fragments, dialogs and adapters
│   └── viewmodel/ # UI state and business operations
├── MainActivity.kt
└── TiffinApp.kt
```

The UI communicates with repositories and ViewModels, while Room provides local persistence. Billing and due calculations are kept in the domain layer.

## Getting started

### Requirements

- Android Studio
- JDK 17
- Android SDK 34
- An Android emulator or physical Android device

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/adityakayande/tiffinmanagement.git
   cd tiffinmanagement
   ```
2. Open the project in Android Studio.
3. Allow Gradle to sync and install the required Android SDK components.
4. Run the `app` configuration on an emulator or connected device.

You can also build from the command line:

```bash
./gradlew :app:assembleDebug
``

On Windows:

```powershell
.\gradlew.bat :app:assembleDebug
``

## Google Drive backup

The app includes Google Sign-In and Google Drive backup/restore code. These flows require a correctly configured Google OAuth client for the Android application (including the appropriate package name and signing certificate fingerprints). Google Drive functionality may not work in a fresh clone until that configuration is supplied.

Do not commit private keys, local SDK paths, OAuth secrets or other machine-specific configuration.

## Project status and scope

This is a practical Android application codebase and reusable starting point, not a hosted multi-tenant SaaS service. Customer-specific versions were tailored to the workflows discussed with individual tiffin and mess operators.

## Author

**Aditya Kayande**  
[GitHub](https://github.com/adityakayande)

## License

No license has been added yet. All rights are reserved unless a license is added to this repository.
