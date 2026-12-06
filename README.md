# Course Grid UI — Flutter Module 13 Assignment

<p align="center"><strong>A Bengali-language Flutter UI assignment presenting course information in a responsive grid layout.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Assignment Objectives](#assignment-objectives)
- [Implemented UI Elements](#implemented-ui-elements)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Run the Application](#run-the-application)
- [How the Screen Is Organized](#how-the-screen-is-organized)
- [Assets](#assets)
- [Testing and Quality Checks](#testing-and-quality-checks)
- [Scope and Limitations](#scope-and-limitations)
- [Possible Improvements](#possible-improvements)
- [License](#license)

## Overview
This repository contains a Flutter interface assignment for Module 13. The application presents course information in a two-column grid using reusable course cards. The interface includes course titles, batch information, remaining-seat labels, countdown labels, and Bengali UI text.

Course information is defined locally in the app. This is a UI assignment rather than a live course-registration, payment, or enrollment service.

## Assignment Objectives
- Build a structured Flutter screen using Material 3.
- Present repeated data in a grid layout.
- Create a reusable widget for course cards.
- Organize sample data separately from repeated UI markup where practical.
- Work with image assets and Bengali interface labels.
- Practice responsive spacing and visual hierarchy.

## Implemented UI Elements
- Material 3 application theme.
- Two-column course grid.
- Reusable `CourseCard` widget.
- Course title and batch information.
- Remaining-seat and countdown labels.
- Bengali interface labels.
- Local sample course data.
- Course artwork referenced from the assets directory.

## Technology Stack
| Technology | Purpose |
|---|---|
| Flutter | Cross-platform UI framework |
| Dart | Programming language |
| Material 3 | Visual component system |
| Local Dart data | Sample course information |
| Flutter asset bundling | Loading course artwork |

## Project Structure
```text
Module_13_Assignment/
├── lib/
│   └── main.dart        # Entry point, sample data, home page, CourseCard
├── assets/
│   └── images/          # Course artwork referenced by the UI
├── pubspec.yaml         # Package and asset configuration
└── README.md
```

## Requirements
- Flutter SDK compatible with the project's SDK constraints.
- Dart SDK bundled with Flutter.
- Android Studio or VS Code with Flutter and Dart extensions.
- Android emulator or supported physical device.

Verify your environment:
```bash
flutter doctor
```

## Getting Started
Clone the repository:
```bash
git clone https://github.com/nurul-00/Module_13_Assignment.git
cd Module_13_Assignment
```

Install dependencies:
```bash
flutter pub get
```

## Run the Application
```bash
flutter run
```

List available devices:
```bash
flutter devices
```

## How the Screen Is Organized
The application entry point and primary UI are contained in `lib/main.dart`.

A typical code walkthrough:
1. Review the Material 3 theme configuration.
2. Inspect the locally defined course data.
3. Find the home page and its grid layout.
4. Review `CourseCard` to understand how each course is displayed.
5. Trace the asset paths used by the course artwork.
6. Check how the grid adapts to the available screen width.

## Assets
The UI references images from `assets/images/`. Confirm that each referenced file exists and that its path is declared in `pubspec.yaml`.

If an image does not appear:
- Check spelling and letter case in the asset path.
- Confirm the asset directory is declared in the package manifest.
- Run `flutter pub get` after changing package configuration.
- Restart the application after asset changes.

## Testing and Quality Checks
Run static analysis:
```bash
flutter analyze
```

Run automated tests:
```bash
flutter test
```

Manually check the layout on narrow and wide screens, confirm Bengali text renders correctly, and verify that all course images load.

## Scope and Limitations
- Course information is defined locally in the app.
- There is no live course catalog API documented.
- The interface is not a real registration or enrollment system.
- Remaining-seat and countdown labels are display content, not verified live availability.
- There is no payment processing or student account workflow documented.

## Possible Improvements
1. Move course data into a dedicated model and data file.
2. Add responsive grid column behavior for phones and tablets.
3. Add a course details screen.
4. Add search and category filters.
5. Add widget tests for the reusable course card.
6. Add accessibility labels for course images and actions.
7. Capture screenshots from the current application.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
