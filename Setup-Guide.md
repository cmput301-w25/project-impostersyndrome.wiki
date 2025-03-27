# Setup Instructions
This document provides step-by-step instructions to set up the development environment for the Mood Tracking Android application, built using Java in Android Studio and hosted on GitHub. The app allows users to post, track, and share mood events, with features like filtering, following, and geolocation etc.

## Prerequisites
Before you begin, ensure you have the following installed on your system:

1. Java Development Kit (JDK):

   - Version: 11 or higher (recommended: JDK 17)
   - Download from [Oracle](https://www.oracle.com/java/technologies/javase-jdk17-downloads.html) or use a package manager like sdkman or Homebrew.
   - Verify installation: java -version in a terminal.
2. Android Studio:

   - Version: 2023.1.1 (Hedgehog) or later
   - Download from [Android Studio](https://developer.android.com/studio).
   - Install with the default settings, including the Android SDK.
3. Git:

   - Version: 2.30 or higher
   - Download from [Git](https://git-scm.com/downloads) or install via a package manager.
   - Verify installation: git --version in a terminal.
4. Firebase Account:

   - Required for Firestore database and authentication.
   - Sign up at [Firebase Console](https://console.firebase.google.com/).
5. GitHub Account:

   - Access to the repository (ensure you have permissions if it’s private).
6. Android Device or Emulator:

   - A physical Android device (API 21 or higher) with USB debugging enabled, or
   - An Android Virtual Device (AVD) configured in Android Studio.

## Installation

1. Clone the repo
```
https://github.com/cmput301-w25/project-impostersyndrome.git
```
2. Open Project in Android Studio

   * Launch Android Studio
   * Select "Open an Existing Project"
   - Navigate to the cloned repository folder and select it

3. Configure the Project

   - Wait for Android Studio to index and sync the project (this may take a few minutes)
   - If prompted, accept any necessary licenses or SDK downloads

4. Build the Project

   - From the menu, select Build > Make Project
   - Resolve any build errors that may appear

5. Run the App

   - Connect an Android device via USB or set up an emulator
   - Ensure USB debugging is enabled on your physical device
   - Click the "Run" button (green triangle) in Android Studio
   - Select your target device when prompted