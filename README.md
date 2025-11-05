# 📱 TiffinApp Android - Native Mobile Application

## 🎯 **Overview**
Native Android application for TiffinApp food delivery platform, built with **Kotlin** and **Android Jetpack** components.

## 🏗️ **Architecture**
- **Pattern**: MVVM (Model-View-ViewModel)
- **Language**: Kotlin
- **UI**: Jetpack Compose / XML Layouts
- **Networking**: Retrofit + OkHttp
- **Local Storage**: Room Database
- **Dependency Injection**: Hilt
- **Backend**: Spring Boot API (../tiffin-api)

## 🚀 **Getting Started**

### **Prerequisites**
- Android Studio Arctic Fox or later
- JDK 11 or higher
- Android SDK API 24+ (Android 7.0)
- Backend server running on `http://localhost:8081`

### **Setup Instructions**

1. **Open in Android Studio**:
   ```bash
   # Open Android Studio and import this project
   File > Open > Select tiffin-android folder
   ```

2. **Install Dependencies**:
   ```bash
   # Sync project with Gradle files
   Tools > Android > Sync Project with Gradle Files
   ```

3. **Configure Backend URL**:
   ```kotlin
   // Update in app/src/main/java/com/tiffin/android/network/ApiConfig.kt
   const val BASE_URL = "http://10.0.2.2:8081/api/" // For emulator
   // const val BASE_URL = "http://192.168.1.x:8081/api/" // For physical device
   ```

4. **Run Application**:
   ```bash
   # Click Run button or press Shift+F10
   ```

## 📱 **Features**

### **✅ Implemented**
- [x] Project structure setup
- [x] Gradle configuration
- [x] Network layer foundation
- [x] Authentication framework
- [x] Navigation architecture

### **🔄 In Development**
- [ ] User authentication (Login/Register)
- [ ] Menu browsing and search
- [ ] Shopping cart functionality
- [ ] Order placement and tracking
- [ ] Payment integration (Razorpay)
- [ ] Real-time notifications
- [ ] Address management with GPS
- [ ] User profile management

### **⏳ Planned**
- [ ] Offline support
- [ ] Push notifications
- [ ] Biometric authentication
- [ ] Dark mode support
- [ ] Admin dashboard (mobile)

## 🛠️ **Development in VS Code**

### **VS Code Extensions Required**
```json
{
  "recommendations": [
    "ms-vscode.vscode-gradle",
    "vscjava.vscode-java-pack",
    "ms-vscode.vscode-kotlin",
    "ms-vscode.vscode-android"
  ]
}
```

### **Build Commands**
```bash
# Clean build
./gradlew clean

# Debug build
./gradlew assembleDebug

# Release build
./gradlew assembleRelease

# Install on device
./gradlew installDebug
```

## 📂 **Project Structure**
```
tiffin-android/
├── app/
│   ├── src/main/
│   │   ├── java/com/tiffin/android/
│   │   │   ├── ui/              # Activities & Fragments
│   │   │   ├── data/            # Repository & API
│   │   │   ├── model/           # Data Models
│   │   │   ├── utils/           # Utilities
│   │   │   └── TiffinApplication.kt
│   │   ├── res/                 # Resources
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── gradle/
├── build.gradle
└── settings.gradle
```

## 🔌 **Backend Integration**

### **API Endpoints**
```kotlin
// Authentication
POST /api/auth/login
POST /api/auth/register
POST /api/auth/verify-otp

// Menu & Dishes
GET /api/dishes
GET /api/dishes/{id}
GET /api/dishes/by-type/{type}

// Orders
POST /api/orders
GET /api/orders
GET /api/orders/{id}

// User Management
GET /api/users/profile
PUT /api/users/profile
GET /api/addresses
POST /api/addresses

// Payments
POST /api/payments/create
POST /api/payments/verify
```

### **WebSocket Connection**
```kotlin
// Real-time order updates
ws://localhost:8081/api/ws/orders
```

## 🔧 **Configuration**

### **Development Environment**
```kotlin
// app/src/debug/java/com/tiffin/android/DebugConfig.kt
object DebugConfig {
    const val BASE_URL = "http://10.0.2.2:8081/api/"
    const val ENABLE_LOGGING = true
    const val MOCK_PAYMENTS = true
}
```

### **Production Environment**
```kotlin
// app/src/release/java/com/tiffin/android/ReleaseConfig.kt
object ReleaseConfig {
    const val BASE_URL = "https://your-domain.com/api/"
    const val ENABLE_LOGGING = false
    const val MOCK_PAYMENTS = false
}
```

## 📱 **Building APK**

### **Debug APK**
```bash
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk
```

### **Release APK**
```bash
./gradlew assembleRelease
# Output: app/build/outputs/apk/release/app-release.apk
```

## 🧪 **Testing**

### **Unit Tests**
```bash
./gradlew test
```

### **Instrumented Tests**
```bash
./gradlew connectedAndroidTest
```

## 📊 **Development Progress**

### **Current Status**: 🏗️ **Foundation Setup Complete**
- ✅ Project structure created
- ✅ Gradle configuration ready
- ✅ Basic architecture established
- 🔄 Ready for feature implementation

### **Next Steps**
1. **Authentication Module** - Login/Register UI and logic
2. **API Integration** - Connect to Spring Boot backend
3. **Menu Module** - Browse dishes and categories
4. **Cart & Orders** - Shopping cart and order placement
5. **Payments** - Razorpay integration
6. **Polish & Testing** - UI/UX improvements and testing

## 🤝 **Contributing**

### **Development Workflow**
1. Create feature branch from `main`
2. Implement feature with tests
3. Ensure APK builds successfully
4. Test on emulator and device
5. Submit pull request

### **Code Style**
- Follow Android Kotlin Style Guide
- Use ktlint for formatting
- Add documentation for public APIs
- Write unit tests for business logic

## 📞 **Support**

- **Backend API**: Ensure `tiffin-api` server is running
- **Android Issues**: Check Android Studio logs
- **Build Issues**: Run `./gradlew clean` and rebuild
- **Network Issues**: Verify backend URL configuration

---

**Built for Android with ❤️ using Kotlin and Spring Boot integration**"# TiffinAndroidApp" 
