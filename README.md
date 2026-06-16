# GJU CTC Center – Android Course Management Application

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-%237F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-%23FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)

## 📝 Overview
This repository contains a native Android mobile application developed as a collaborative team project for the **Consulting and Training Center (CTC)** at the German Jordanian University. 

The application serves as a comprehensive management ecosystem designed to streamline course administrative tasks, handle multi-role workflows, and synchronize schedule changes in real time. Built natively using **Kotlin** and **Jetpack Compose / Material 3 Design principles**, the app relies on **Firebase** for fast backend integration, live document updates, and identity management.

---

## 🚀 Key Architectural Modules & Features

Based on the decoupled codebase structure, the app segregates user privileges and features across several interconnected modules:

### 👥 Multi-Role User Ecosystem
The application enforces strict structural access control based on user authentication profiles, separating the user interface into distinct dashboard ecosystems:
* **Admin Controls (`AdminReportsScreen.kt`):** Grants administrative personnel access to generate performance metrics, check enrollment figures, and review internal center summaries.
* **Trainer System (`TrainerListScreen.kt`, `TrainerDetailScreen.kt`):** Provides specialized listings and detail panels tailored to course instructors, allowing them to track active training rosters.
* **Publisher Interface (`PublisherDashboardScreen.kt`):** A dedicated hub built for content managers to organize, construct, and publish new course programs directly to the public catalog feed.

### 📚 Course Operations & State Control
* **Dynamic CRUD Interface (`CreateCourseScreen.kt`, `EditCourseScreen.kt`):** Streamlines course creation workflows, enabling rapid updates to titles, descriptions, and class requirements.
* **Reactive UI State (`CourseFormState.kt`, `CourseViewModel.kt`):** Implements modern architectural guidelines by managing form validation inputs, data stream lifecycles, and temporary UI state cleanly through asynchronous ViewModels.
* **Comprehensive Directories (`CourseListScreen.kt`, `CourseDetailsScreen.png`):** Features scannable lists and rich informative sheets mapping out individual training topics.

### ⚡ Infrastructure & Live Backend Integration
* **Identity Management (`SignInScreen.kt`, `RegistrationScreen.kt`):** Connects to **Firebase Authentication** for secure account creation, credentials handling, and persistent session tokens.
* **Real-Time Sync (`google-services.json`):** Fully integrated with a cloud-hosted database provider, ensuring that any modifications pushed from the publisher dashboard propagate instantly to student and trainer clients without manual view refreshes.
* **Context Awareness (`NotificationsScreen.kt`, `ViewProfileScreen.kt`):** Supports interactive notifications panels and modular user summary sheets to view ongoing accounts modifications.

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Target Platform** | Android SDK (Native) |
| **Programming Language** | Kotlin (`.kt`) |
| **Build Automation** | Gradle Kotlin DSL (`build.gradle.kts`, `settings.gradle.kts`) |
| **Database & Auth** | Firebase Realtime Database / Firestore, Firebase Authentication |
| **System Configuration** | Android Manifest XML Architecture (`AndroidManifest.xml`) |

---

## 📂 Structural Codebase Inventory
An evaluation of the main repository layout reveals the following key structural building blocks:

```text
├── App Configuration & Build System
│   ├── AndroidManifest.xml        # Declares hardware permissions and active app entries
│   ├── build.gradle.kts           # Configures Kotlin compilers and engine dependencies
│   ├── settings.gradle.kts        # Defines project and module naming layouts
│   └── google-services.json       # Secure link credentials for active Firebase utilities
│
├── 🎨 Design Tokens & UI Foundations
│   ├── Color.kt                  # Custom corporate branding palette schemas
│   └── Theme.kt                  # Material Design structures for unified typography/shapes
│
└── 🧩 MVVM Screen Components
    ├── Main/                      # MainActivity.kt (Core app lifecycle launcher)
    ├── Authentication/            # RegistrationScreen.kt, SignInScreen.kt
    ├── ViewModels & State/        # CourseViewModel.kt, CourseFormState.kt
    ├── Dashboards/                # PublisherDashboardScreen.kt, AdminReportsScreen.kt
    └── Profiles & Lists/          # ProfileScreen.kt, TrainerListScreen.kt, CourseListScreen.kt
