# Typefy-1.0.2v
🌿 Typerfy: Botanical Text Designer

Turn your words into living art. Type a short phrase and watch vines, leaves and blossoms grow around your letters.

Typerfy is an Android app that turns plain text into stylish, nature-inspired typography. It works fully offline, needs no account, and collects no data.

✨ Features

• Animated botanical effects: vines, leaves and blossoms grow around your text in real time
• Multiple themes: Rose Garden, Sakura Zen, Coral Abyss and more, each with its own palette
• Image export: save your design as a high-quality image
• Video export: record the growing animation as a smooth video
• Easy sharing: share straight from the app to friends or social media
• Offline and private: no internet permission, no tracking, no ads

📸 Screenshots

Screenshots coming soon.

📲 Download

Get the latest APK from the Releases page.

1. Download the .apk file to your phone.
2. Open it and allow Install unknown apps if Android asks.
3. Tap Install.

Note: current builds are debug builds for testing.

🛠️ Built With

• Kotlin
• Jetpack Compose for the UI
• Gradle (Kotlin DSL) with a version catalog
• Custom canvas engine for the botanical simulation and rendering
• Unit tests for the simulation, image conversion and exporters

🧱 Project Structure

Typefy.fixed
├── app/
│   └── src/
│       ├── main/        # App source, resources, manifest
│       └── test/        # Unit and Robolectric tests
├── gradle/              # Gradle wrapper and version catalog
├── build.gradle.kts
├── settings.gradle.kts
└── .env.example         # Environment variable template

🚀 Build From Source

Requirements

• Android Studio (latest stable)
• JDK 17 or newer

Steps

1. Clone the repository:
git clone https://github.com/hex-muhin/Typefy.fixed.git
cd Typefy.fixed
2. Open the folder in Android Studio and wait for Gradle sync to finish.
3. Create a debug keystore in the project folder if the build asks for one:
keytool -genkey -v -keystore debug.keystore -storepass android \
  -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 \
  -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
4. Build the debug APK:
./gradlew assembleDebug
5. Find it at app/build/outputs/apk/debug/app-debug.apk.

Build in the cloud (no computer needed)

This repo includes a GitHub Actions workflow at .github/workflows/build.yml.

1. Go to the Actions tab.
2. Choose Build APK and tap Run workflow.
3. When it finishes, download typerfy-debug-apk from the run's Artifacts section.

Release build

Create your own release keystore and keep it safe. If you lose it, you cannot update your app. Then set these environment variables and run the release task:

KEYSTORE_PATH, STORE_PASSWORD, KEY_PASSWORD
./gradlew assembleRelease   # APK
./gradlew bundleRelease     # AAB for Google Play

Never commit keystores or passwords to the repository.

🧪 Tests

./gradlew test

🔒 Privacy

• No internet permission
• No analytics, ads or tracking
• No account or sign-in
• Exported images and videos stay on your device unless you choose to share them

🗺️ Roadmap

• ☐ More themes
• ☐ More fonts and text styles
• ☐ Custom colors
• ☐ Release minification (R8) for smaller, harder-to-decompile builds
• ☐ Play Store release

🤝 Contributing

Ideas and bug reports are welcome. Open an issue, or fork the repo and send a pull request.

📄 License

Add your license here (for example MIT). Until you choose one, all rights are reserved.

👤 Author

Made by hex-muhin.
