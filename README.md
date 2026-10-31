# MADT Lab #1 – IDE Configuration and "Hello World" Android Application

## Project Overview
This project is developed as part of MADT Lab #1. It demonstrates Android Studio IDE configuration, project structuring using Empty Views Activity, XML UI layout design, Kotlin event handling, Git version control workflows (branching, merging, commits), and safe Git history management (`git revert`).

## Assignment Objectives
1. Install and configure Android Studio IDE and Virtual Devices (AVDs).
2. Create a clean Android project (`Hello_World`) using Empty Views Activity and Kotlin.
3. Implement interactive UI elements (TextView and Buttons) with event listeners.
4. Add text modification, text color change, and background color change functionalities.
5. Perform professional Git workflows including feature branching (`FT1Branch`), merging into `main`, committing iteratively by stage, and demonstrating safe history revert (`git revert`).

## Technologies Used
- **Programming Language**: Kotlin (1.9.23)
- **UI Framework**: Android XML Views & Material3 Components
- **Build System**: Android Gradle Plugin (8.3.2) & Gradle
- **Version Control**: Git & GitHub

## Development Environment
- **Operating System**: Windows 11
- **IDE**: Android Studio
- **SDK**: Android SDK API 34 / 37

## AVD Configurations
- **AVD 1**: Pixel 7 Pro (API 34)
- **AVD 2**: Medium Phone (API 37)

## Project Folder Structure
```
Hello_World/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/helloworld/MainActivity.kt
│   │   │   ├── res/
│   │   │   │   ├── layout/activity_main.xml
│   │   │   │   ├── values/ (colors.xml, strings.xml, themes.xml)
│   │   │   │   └── xml/ (backup_rules.xml, data_extraction_rules.xml)
│   │   │   └── AndroidManifest.xml
│   │   ├── test/
│   │   └── androidTest/
│   └── build.gradle.kts
├── gradle/
├── evidence/
├── .gitignore
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties
├── settings.gradle.kts
└── README.md
```

## Application Functionality & Stages
1. **Initial Setup (Stage 0)**: Project structure, Gradle config, and initial Git setup.
2. **Text Change (Stage A)**: Clicking the "Change Text" button updates the TextView message to `"Welcome to the Web World!"`.
3. **Text Color Change (Stage B)**: Clicking the "Change Text Color" button changes the TextView text color to red.
4. **Background Color Change (Stage C - FT1Branch)**: Developed on `FT1Branch`, clicking the "Change Background" button changes the main layout background to light grey.
5. **Merging (Stage D)**: `FT1Branch` merged into `main` via non-fast-forward merge.
6. **Revert Demonstration (Stage E)**: Added `//Code for revert` comment, committed, and safely reverted using `git revert` while preserving application functionality.

## Git Commit History
- `7c2f588` - Revert "Step D - Add comment for revert demonstration"
- `3fd336a` - Step D - Add comment for revert demonstration
- `63d6c12` - Merge branch 'FT1Branch' into main
- `0fb4eb9` - Step C - Add background color change functionality (FT1Branch)
- `8b4e6cd` - Step B - Add text color change functionality
- `70ec0c0` - Step A - Add TextView and text change functionality
- `04f5c81` - Initial commit - Android Studio project setup

## Build Verification Results
- **Status**: Build finished successfully (`app:assembleDebug`).
- **Compilation**: Clean Kotlin and Java compilation with zero errors or warnings.
