# React Native Todo App (Expo)

A simple, accessible, and persistent To‑Do list mobile app built with React Native (Expo). Features:

- Add, edit, delete tasks
- Mark tasks complete / incomplete
- Filter: All / Active / Completed
- Persistent storage using AsyncStorage
- Keyboard-friendly and responsive layout

This is provided as source files you can drop into an Expo project.

Requirements
- Node.js (16+ recommended)
- Expo CLI (optional; you can use npx)
- A phone or emulator (Expo Go on device is easiest)

Quickstart (recommended: create a new Expo app and replace files)

1. Create a new Expo app:
   ```bash
   npx create-expo-app todo-app
   cd todo-app
   ```

2. Install AsyncStorage dependency:
   ```bash
   npx expo install @react-native-async-storage/async-storage
   ```

3. Replace `App.js` with the provided `App.js`, then create the `components/` and `utils/` files as shown.

4. Start the app:
   ```bash
   npx expo start
   ```
   Open on your device using the Expo Go app or run on an iOS/Android simulator.

Project structure (recommended)
- App.js
- components/
  - TodoInput.js
  - TodoItem.js
- utils/
  - storage.js
- README.md

If you'd like TypeScript annotations, animations, synchronization with cloud storage, or tests (Jest/Detox), I can add them. Enjoy!