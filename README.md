# Android SOAP Client - Kotlin with KSOAP2

A modern Android application demonstrating SOAP web service integration using Kotlin and KSOAP2 library. This project provides a complete client implementation for managing bank accounts through SOAP services.

## 📱 Features

- **Account Management**: View, create, and delete bank accounts
- **SOAP Integration**: Seamless communication with SOAP web services using KSOAP2
- **Modern UI**: Material Design components with RecyclerView for efficient list display
- **Async Operations**: Non-blocking network operations using Kotlin Coroutines
- **Type Safety**: Kotlin data classes and enums for type-safe data handling

## 🛠 Technologies

- **Language**: Kotlin
- **Platform**: Android (API Level 21+)
- **SOAP Library**: KSOAP2 Android (v3.6.2)
- **UI Framework**: Material Design Components
- **Architecture**: MVVM-ready structure
- **Concurrency**: Kotlin Coroutines
- **Build System**: Gradle with Kotlin DSL

## 📋 Prerequisites

- Android Studio Hedgehog (2023.1.1) or later
- JDK 11 or higher
- Android SDK with API Level 21+ (Android 5.0 Lollipop)
- SOAP web service running on `http://10.0.2.2:8082/services/ws` (for Android emulator)
  - For physical devices, replace `10.0.2.2` with your local machine's IP address

## 🚀 Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd Client-Soap-Android-Kotlin-avec-KSOAP
   ```

2. **Open in Android Studio**

   - Launch Android Studio
   - Select "Open an existing project"
   - Navigate to the cloned directory

3. **Sync Gradle**

   - Android Studio will automatically sync Gradle dependencies
   - Wait for the sync to complete

4. **Configure the SOAP Service URL**

   - If using an emulator: The default URL `http://10.0.2.2:8082/services/ws` should work
   - If using a physical device: Update the URL in `app/src/main/java/ma/projet/soapclient/ws/Service.kt`
     ```kotlin
     private val URL = "http://YOUR_LOCAL_IP:8082/services/ws"
     ```

5. **Build and Run**
   - Connect an Android device or start an emulator
   - Click "Run" or press `Shift+F10`

## 📁 Project Structure

```
app/
├── src/
│   ├── main/
│   │   ├── java/ma/projet/soapclient/
│   │   │   ├── MainActivity.kt          # Main activity with UI logic
│   │   │   ├── adapter/
│   │   │   │   └── CompteAdapter.kt     # RecyclerView adapter for accounts
│   │   │   ├── beans/
│   │   │   │   └── Compte.kt            # Data classes and enums
│   │   │   └── ws/
│   │   │       └── Service.kt           # SOAP service client
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   ├── activity_main.xml    # Main activity layout
│   │   │   │   ├── item.xml             # Account item layout
│   │   │   │   └── popup.xml            # Add account dialog layout
│   │   │   └── values/
│   │   │       └── strings.xml          # String resources
│   │   └── AndroidManifest.xml
│   └── test/                            # Unit tests
└── build.gradle.kts                     # Module build configuration

build.gradle.kts                          # Project build configuration
gradle/libs.versions.toml                 # Dependency version catalog
```

## 🔧 Key Components

### Service.kt

The SOAP service client that handles all web service communications:

- `getComptes()`: Retrieves list of all accounts
- `createCompte()`: Creates a new account
- `deleteCompte()`: Deletes an account by ID

### MainActivity.kt

Main activity managing the UI and user interactions:

- RecyclerView for displaying accounts
- Dialog for adding new accounts
- Delete confirmation dialogs

### CompteAdapter.kt

RecyclerView adapter for efficiently displaying account lists with Material Design components.

### Compte.kt

Data model containing:

- `Compte` data class with id, solde, dateCreation, and type
- `TypeCompte` enum (COURANT, EPARGNE)

## 🔌 SOAP Service Configuration

The application connects to a SOAP service with the following configuration:

- **Namespace**: `http://ws.soapAcount/`
- **Methods**:
  - `getComptes`: Retrieve all accounts
  - `createCompte`: Create a new account (parameters: solde, type)
  - `deleteCompte`: Delete an account (parameter: id)

### Important Note: IP Address for Emulator

- `10.0.2.2` is a special IP address that Android emulators use to access the host machine's localhost
- For physical devices, replace with your computer's local IP address (e.g., `192.168.1.100`)

## 🎨 UI Features

- **Material Design**: Modern Material Design 3 components
- **RecyclerView**: Efficient list rendering with custom adapter
- **Material Dialogs**: Beautiful dialog boxes for user interactions
- **Toast Notifications**: User feedback for operations
- **Chip Components**: Visual type indicators for account types

## 📝 Usage

1. **View Accounts**: The app automatically loads and displays all accounts on launch
2. **Add Account**:
   - Tap the "Ajouter" button
   - Enter the account balance (solde)
   - Select account type (COURANT or EPARGNE)
   - Tap "Ajouter" to create
3. **Delete Account**:
   - Tap "Supprimer" on any account item
   - Confirm deletion in the dialog

## 🧪 Testing

Run unit tests:

```bash
./gradlew test
```

Run instrumented tests:

```bash
./gradlew connectedAndroidTest
```

## 📦 Dependencies

- `androidx.core:core-ktx` - Kotlin extensions for Android
- `androidx.appcompat:appcompat` - App compatibility library
- `com.google.android.material:material` - Material Design components
- `androidx.recyclerview:recyclerview` - RecyclerView (included via Material)
- `com.google.code.ksoap2-android:ksoap2-android:3.6.2` - KSOAP2 library
- `org.jetbrains.kotlinx:kotlinx-coroutines-android` - Coroutines (via lifecycle)

## 🔐 Permissions

The app requires the following permission:

- `INTERNET`: To communicate with the SOAP web service

## 📄 License

This project is provided for educational purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📞 Support

For issues or questions, please open an issue in the repository.

---

**Note**: Ensure your SOAP web service is running and accessible before using this client application.
