# LingoBreeze - My Vocabulary

A full-stack vocabulary learning application built with Flutter (frontend) and Node.js/Express (backend). Save and manage your vocabulary words with Firestore integration.

## 📱 Project Overview

**LingoBreeze** is an internship assignment project that demonstrates clean architecture, state management with Riverpod, and Firebase integration.

### Features
- 📚 Fetch vocabulary words from API
- 💾 Save words to Firebase Firestore
- 🔍 Search and filter saved words
- 🎨 Modern Material 3 UI
- 🔄 Pull-to-refresh functionality
- 📱 Cross-platform (Android & iOS)

## 📁 Project Structure

```
lingobreeze/
├── backend/                    # Node.js/Express API Server
│   ├── package.json
│   ├── server.js
│   └── README.md
│
├── lib/                        # Flutter Application
│   ├── core/                   # Core utilities, constants
│   ├── features/               # Feature modules
│   │   └── vocabulary/
│   │       ├── data/
│   │       ├── domain/
│   │       └── presentation/
│   ├── main.dart
│   └── ...
│
├── android/                    # Android native code
├── ios/                        # iOS native code
├── pubspec.yaml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

**For Backend:**
- Node.js v14+ 
- npm or yarn

**For Flutter:**
- Flutter SDK (3.8.1+)
- Android Studio / Xcode
- Firebase Project

### Backend Setup

1. Navigate to backend folder:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm start
```

Server runs on `http://localhost:3000`

**API Endpoint:**
- `GET /words` - Fetch all vocabulary words
- Response: Array of vocabulary objects with `word`, `meaning`, and `translation`

For detailed backend setup, see [backend/README.md](backend/README.md)

### Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Create a new project or use existing
3. Enable Firestore Database
4. Set up authentication (optional)
5. Download `google-services.json` (Android)
6. Download `GoogleService-Info.plist` (iOS)

### Flutter Setup

1. Navigate to Flutter app:
```bash
cd .
```

2. Get dependencies:
```bash
flutter pub get
```

3. Update API endpoint in the code (if hosting backend):
   - Change `http://localhost:3000` to your backend URL
   - In: `lib/core/services/api_service.dart`

4. Run the app:
```bash
flutter run
```

## 📦 Dependencies

### Flutter
- **flutter_riverpod** - State management
- **firebase_core** - Firebase initialization
- **cloud_firestore** - Firestore database
- **http** - HTTP requests

### Backend
- **express** - Web framework
- **cors** - Cross-origin support

## 🏗️ Architecture

The project follows **Clean Architecture** principles:

### Layers

1. **Presentation Layer** (`lib/features/vocabulary/presentation/`)
   - Screens, Widgets
   - Riverpod providers for state management
   - UI logic

2. **Domain Layer** (`lib/features/vocabulary/domain/`)
   - Entities
   - Repository interfaces
   - Use cases (business logic)

3. **Data Layer** (`lib/features/vocabulary/data/`)
   - Models (with serialization)
   - API Service
   - Firestore Service
   - Repository implementation

4. **Core Layer** (`lib/core/`)
   - Constants
   - Utilities
   - Services

### State Management

Using **Riverpod** for:
- Dependency injection
- State management
- Provider composition
- Async state handling (loading, error, success)

## 🔐 Features

### Vocabulary Management
- **Fetch**: Get words from Node.js API
- **Save**: Store selected words to Firestore
- **View**: Display all saved words
- **Search**: Filter words by name
- **Refresh**: Pull-to-refresh functionality

### UI States
- ✅ **Success** - Display words with Material 3 cards
- 🔄 **Loading** - Material 3 loading indicator
- ❌ **Error** - Error message with retry button
- 📭 **Empty** - Empty state message

## 🌐 Backend Deployment

### Option 1: Render (Recommended for Free Tier)

1. Push code to GitHub
2. Go to [Render](https://render.com)
3. Create new Web Service
4. Connect GitHub repository
5. Set build command: `npm install`
6. Set start command: `npm start`
7. Deploy and get your URL

### Option 2: Heroku, Railway, or Others
Follow similar deployment steps - push to git, configure build/start commands.

### Update Flutter App
Once backend is hosted, update the API endpoint in Flutter code.

## 🛠️ Development

### Backend Development
```bash
cd backend
npm start
```

### Flutter Development
```bash
flutter run -d <device>
```

## 📝 AI Contribution

This project was built with AI assistance for:
- Architecture design and planning
- Code scaffolding and generation
- Clean code patterns and best practices
- Documentation and README creation

## 📄 License

This project is part of an internship assignment.

## 🤝 Support

For issues or questions:
1. Check individual README files
2. Review architecture in domain/data/presentation layers
3. Verify Firebase and API configurations

---

**Built with ❤️ using Flutter & Node.js**
