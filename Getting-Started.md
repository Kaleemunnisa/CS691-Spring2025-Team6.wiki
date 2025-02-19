## 💻 Installation

To get the project up and running locally, follow these steps:

1. **Clone the repository**:

   ```bash
   git clone https://github.com/Kaleemunnisa/CS691-Spring2025-Team6.git
   cd CS691-Spring2025-Team6
   ```

2. **Install dependencies**:

   For the **frontend (Expo/React Native)**:

   ```bash
   cd frontend
   npm install
   ```

   For the **backend (Node.js, Express)**:

   ```bash
   cd backend
   npm install
   ```

3. **Set up Firebase**:

   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/).
   - Set up **Firebase Authentication** and **Firestore** as per the instructions in the [Firebase documentation](https://firebase.google.com/docs).
   - Add your Firebase config details in your project. [firebaseConfig.js](../CS691-Spring2025-Team6/frontend/firebaseConfig.js)

4. **Start Expo Development Server**:

   - Go to the **frontend** directory and run:

   ```bash
   cd frontend
   npx expo start
   ```

   This will start the Expo development server, and you'll see a QR code in the terminal or a link to open the app in the Expo Go app on your phone or in a simulator.

   - If you don't have the **Expo Go app** installed, you can download it from the App Store (iOS) or Google Play Store (Android).
   - Alternatively, you can run the app in an iOS simulator or Android emulator.

5. **Start the Backend Server** (Optional if your project includes a backend):

   If you're working with the backend (Node.js/Express):

   ```bash
   cd backend
   npm start
   ```

   The backend will start at [localhost:3000](http://localhost:3000) or the specified port.

---

### Key Updates for Expo:

- You only need to install **Expo CLI** and run `npx expo start` to start the frontend.
- **Expo Go** will be used for testing the app on your device.
- If you’re using **Expo Managed Workflow**, there’s no need for a physical Android/iOS device for testing, as it works with simulators or Expo Go on any device.

---
