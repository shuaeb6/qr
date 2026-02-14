# Aasan Hifz - Quran Memorization & Learning App

A comprehensive Flutter application designed to help Muslims memorize and learn the Quran with features like audio playback, progress tracking, and interactive learning tools.

## 📱 Screenshots
> Add screenshots here

## 🎥 Demo
> Add demo video/GIF here

## 📖 Description

Aasan Hifz (Easy Memorization) is a dedicated Quran learning platform that provides an intuitive and feature-rich experience for Muslims to memorize the Quran. The app includes complete Quran text in Uthmani script, high-quality audio recitations, translation support, and progress tracking features to make Quran memorization accessible and effective.

## ✨ Features

### Quran Reading Features
- **Complete Quran Text**: All 114 Surahs in beautiful Uthmani script
- **Multiple Translations**: English Sahih International translation
- **Juz-wise Organization**: Access content by Juz (parts) for systematic learning
- **Surah Information**: Detailed information about each Surah
- **Bookmarks**: Save your reading progress
- **Night Mode**: Easy reading in low light conditions

### Audio Features
- **High-Quality Recitation**: Professional Quran recitations
- **Audio Service**: Background audio playback
- **Repeat Mode**: Loop verses for memorization
- **Playback Controls**: Play, pause, seek functionality
- **Offline Audio**: Download and listen offline
- **Audio Session Management**: Seamless audio experience

### Memorization Tools
- **Progress Tracking**: Track memorization progress by Surah and Juz
- **Revision Reminders**: Scheduled notifications for revision
- **Memorization Stats**: Visual progress with animations
- **Daily Goals**: Set and achieve daily memorization targets

### Learning Features
- **Scrollable Position List**: Easy navigation through verses
- **Search Functionality**: Search within Quran text
- **Tajweed Colors**: (Optional) Color-coded Tajweed rules
- **Word-by-Word**: Detailed word analysis

### Authentication & Sync
- **Firebase Authentication**: Secure login with Google and Apple Sign-In
- **Cloud Sync**: Access progress across devices
- **Offline Mode**: Full functionality without internet
- **Profile Management**: Personal user profiles

### UI/UX Features
- **Beautiful Animations**: Lottie and Flutter animations
- **Smooth Transitions**: Page transitions for better UX
- **Material Design**: Modern, clean interface
- **Custom Fonts**: Google Fonts integration
- **SVG Support**: Crisp icon rendering
- **Responsive Design**: Works on all screen sizes

## 🛠 Tech Stack

- **Framework**: Flutter 3.5+
- **Language**: Dart
- **State Management**: Provider & Riverpod
- **Backend**: Firebase
  - Firebase Auth (Google & Apple Sign-In)
  - Cloud Firestore (User data & progress)
  - Cloud Functions (Backend logic)
  - Firebase Storage (Audio files)
- **Audio**: 
  - Just Audio (Audio playback)
  - Audio Service (Background audio)
- **Networking**: HTTP & Dio for API calls
- **Storage**: 
  - Shared Preferences (Local settings)
  - Path Provider (File storage)
- **UI Libraries**:
  - Google Fonts
  - Flutter Animate
  - Lottie (Animations)
  - Flutter SVG
  - Flutter Staggered Animations
- **Other Features**:
  - Scrollable Positioned List (Verse navigation)
  - Flutter Local Notifications (Reminders)
  - Permission Handler
  - Timezone support
  - Connectivity Plus (Network status)
  - Flutter Cache Manager (Asset caching)

## 🏗 Architecture

### Project Structure
```
lib/
├── models/
│   ├── surah_model.dart
│   ├── verse_model.dart
│   ├── juz_model.dart
│   └── progress_model.dart
├── screens/
│   ├── home/              # Main dashboard
│   ├── quran/             # Quran reading screen
│   ├── audio/             # Audio player
│   ├── progress/          # Progress tracking
│   ├── profile/           # User profile
│   └── auth/              # Authentication
├── services/
│   ├── quran_service.dart
│   ├── audio_service.dart
│   ├── firebase_service.dart
│   └── notification_service.dart
├── providers/             # State management
├── widgets/               # Reusable components
└── assets/
    ├── quran/             # Quran text files
    │   ├── surahdata/
    │   └── juzdata/
    ├── audio/             # Audio files
    ├── images/            # App images
    ├── animations/        # Lottie files
    └── logos/             # App icons
```

### Data Structure
```
assets/
├── newData/
│   ├── surahdata/
│   │   └── quran-uthmani/    # Arabic text
│   └── juzdata/
│       ├── quran-uthmani/    # Arabic text
│       └── en.sahih/         # English translation
```

## 👨‍💻 My Role & Contributions

**Position**: Lead Developer & System Architect

### Key Responsibilities
- Designed complete application architecture for Quran learning
- Developed intuitive UI for seamless reading experience
- Implemented robust audio playback system with background support
- Built comprehensive progress tracking system
- Integrated Firebase authentication with multiple sign-in methods
- Created efficient data loading and caching system
- Designed memorization tracking algorithms
- Led small development team in feature implementation

### Technical Contributions
- Architected offline-first data structure for Quran text
- Implemented efficient audio streaming and caching
- Built reactive state management with Provider
- Developed custom animations for enhanced UX
- Created notification system for revision reminders
- Implemented cloud synchronization for user progress
- Optimized app performance for low-end devices

### Design Contributions
- Designed clean, distraction-free reading interface
- Created color scheme respecting Islamic aesthetics
- Implemented accessibility features for all users
- Designed progress visualization components

## 🚀 Getting Started

### Prerequisites
```bash
flutter --version  # Flutter 3.5 or higher
dart --version     # Dart 3.5 or higher
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/aasan-hifz.git
cd aasan-hifz
```

2. Install dependencies
```bash
flutter pub get
```

3. Set up Firebase
- Create Firebase project
- Add Firebase configuration files
- Enable Authentication (Google, Apple)
- Set up Firestore database
- Configure Cloud Functions

4. Run the app
```bash
flutter run
```

## 📦 Dependencies

Key dependencies:
- `firebase_core: ^4.3.0` - Firebase initialization
- `firebase_auth: ^6.1.3` - Authentication
- `cloud_firestore: ^6.1.1` - Database
- `cloud_functions: ^6.0.5` - Backend functions
- `just_audio: ^0.10.5` - Audio playback
- `audio_service: ^0.18.18` - Background audio
- `google_sign_in: ^7.2.0` - Google authentication
- `sign_in_with_apple: ^7.0.1` - Apple authentication
- `provider: ^6.1.2` - State management
- `lottie: ^3.3.1` - Animations
- `flutter_animate: ^4.5.2` - Animations
- `scrollable_positioned_list: ^0.3.8` - Verse navigation
- `flutter_local_notifications: ^19.5.0` - Reminders
- `shared_preferences: ^2.5.2` - Local storage
- `google_fonts: ^7.0.2` - Typography

## 🎯 Key Features Explained

### Audio Playback
- Seamless background playback while app is minimized
- Queue management for continuous recitation
- Playback speed control
- Download for offline listening

### Progress Tracking
- Per-Surah completion tracking
- Juz-based progress
- Daily/weekly/monthly statistics
- Visual progress indicators

### Memorization Tools
- Verse-by-verse memorization mode
- Hide/reveal text for testing
- Repetition counter
- Revision scheduler

## 🔐 Security Features

- Firebase Authentication with secure OAuth
- Encrypted local storage
- Secure cloud data synchronization
- Permission-based access control

## 📊 Performance Optimization

- Lazy loading of Quran text
- Audio streaming with caching
- Efficient state management
- Image and asset optimization
- Background task optimization

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](../LICENSE) file for details.

## 📧 Contact

**Developer**: Shoeb
**Project Link**: [https://github.com/yourusername/aasan-hifz](https://github.com/yourusername/aasan-hifz)

---

Built with ❤️ for the Muslim Ummah
