
# Blueprint: My App

## Overview

This document outlines the architecture and features of "My App," a comprehensive mobile application built with Flutter and Firebase. The app provides a secure and personalized user experience, with features including authentication, a personal diary, and real-time weather information.

## Implemented Features

### 1. **User Authentication**

*   **Authentication Flow:** A complete authentication system allows users to sign up, sign in, and reset their password.
    *   `auth_gate.dart`: Manages the user's authentication state, directing them to the login screen or the home page.
    *   `auth_service.dart`: Handles all authentication logic, including communication with Firebase Authentication.
    *   `login_page.dart`: The user interface for signing in.
    *   `registration_page.dart`: The user interface for creating a new account.
    *   `forgot_password_page.dart`: The user interface for resetting a forgotten password.

### 2. **Main Application**

*   **Main Interface (`HomePage`):** A dashboard-style home screen that greets the user and provides navigation to different app features like "Weather" and "Diary". It also includes a "SPECIAL FOR YOU" section with Bible quotes.
*   **Journal Page (`JournalPage`):** The screen where users can view, add, edit, and delete their journal entries. The UI has been redesigned to feature a cleaner layout, a floating action button for adding entries, and restyled entry cards.
    *   **Expanded Journal View:** When a user taps on a journal entry, it expands into a detailed view, showing the full content of the entry. This view also has a back button and an edit button.
    *   **Journal Entry Dialog:** A dialog for adding and editing journal entries with separate fields for title and content.
    *   **Journal List:** A list of all journal entries, displayed in descending chronological order.
    *   **Confirmation Dialog:** A confirmation dialog is now displayed before deleting a journal entry to prevent accidental data loss.
*   **Weather Page (`weather_page.dart`):** A dedicated screen to display current weather conditions.
*   **Presence Service (`presence_service.dart`):** This service likely tracks the user's online or offline status in real time.

### 3. **Styling and Theming**

*   **Styling:** The application uses the `google_fonts` package for custom typography and a consistent color scheme based on Material Design principles.

### 4. **Backend and Services**

*   **Firebase Integration (`firebase_options.dart`):** The application is connected to a Firebase project, which provides backend services such as authentication, and likely Firestore or Realtime Database for data storage.

