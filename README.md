# ChatApp

This is a simple Android chat application with Google Sign-In.

## Prerequisites

- Android SDK
- Android Studio (recommended) or command-line tools
- A Google account

## How to Build

1.  **Configure Google Sign-In:**
    - Go to the [Google API Console](https://console.developers.google.com/).
    - Create a new project or select an existing one.
    - Enable the **Google Sign-In API**.
    - Create an **OAuth 2.0 client ID**.
        - Select **Android** as the application type.
        - Enter the package name: `com.example.chatapp`.
        - You will need to generate a SHA-1 fingerprint for your debug and release keystores. For the debug keystore, you can use the following command:
          ```bash
          keytool -exportcert -keystore ~/.android/debug.keystore -list -v
          ```
        - The password for the debug keystore is `android`.
    - Download the `google-services.json` file and place it in the `app` directory of this project.

2.  **Build the app:**
    - Open the project in Android Studio and click **Run**.
    - Or, use the command line:
      ```bash
      ./gradlew assembleDebug
      ```

## How to Use

1.  Launch the app on an Android device or emulator.
2.  Click the **Sign in with Google** button.
3.  Select your Google account.
4.  You will be taken to the chat screen.
5.  You can send messages and receive mock responses.
