# BurgaBliss 🍔

A modern React Native mobile application for ordering delicious burgers with a seamless user experience. Built with Expo and TypeScript, featuring Firebase backend integration.

## 🎯 Features

- **User Authentication**: Secure login and signup with Firebase
- **Browse Burgers**: Explore menu items with detailed information and images
- **Shopping Cart**: Add/remove items and manage orders
- **Favorites**: Save favorite burger items for quick access
- **Order Management**: Track order history and order status
- **User Profile**: Manage personal information and preferences
- **Admin Dashboard**: Monitor and manage orders
- **Promotions**: View active promotions and special deals
- **Gallery**: Browse restaurant and burger images
- **Reviews & Ratings**: Leave feedback on orders
- **Contact Support**: Get in touch with customer support
- **Dark/Light Mode**: Adaptive theming based on device settings

## 🛠 Tech Stack

- **Framework**: React Native with Expo
- **Language**: TypeScript
- **Navigation**: Expo Router (file-based routing)
- **Backend**: Firebase (Authentication & Realtime Database)
- **UI**: Custom themed components
- **Styling**: Platform-specific (iOS/Android)

## 📱 Project Structure

```
BurgaBliss/
├── app/                          # App screens and routes
│   ├── _layout.tsx              # Root layout
│   ├── landing.tsx              # Landing/welcome screen
│   ├── login.tsx                # User login
│   ├── signup.tsx               # User registration
│   ├── gallery.tsx              # Image gallery
│   ├── contact.tsx              # Contact support
│   ├── promotions.tsx           # Promotions page
│   ├── review.tsx               # Order reviews
│   ├── order-success.tsx        # Order confirmation
│   ├── (tabs)/                  # Tabbed navigation container
│   │   ├── _layout.tsx          # Tab layout
│   │   ├── home.tsx             # Home/menu screen
│   │   ├── cart.tsx             # Shopping cart
│   │   ├── favorites.tsx        # Favorite items
│   │   ├── about.tsx            # About restaurant
│   │   └── profile.tsx          # User profile
│   ├── admin/                   # Admin section
│   │   ├── index.tsx
│   │   └── dashboard.tsx        # Admin dashboard
│   └── burger-details/
│       └── [id].tsx             # Dynamic burger details page
│
├── components/                   # Reusable UI components
│   ├── InputField.tsx           # Form input component
│   ├── LogoHeader.tsx           # App logo header
│   ├── ThemedText.tsx           # Platform-themed text
│   ├── ThemedView.tsx           # Platform-themed container
│   ├── ParallaxScrollView.tsx   # Parallax scroll effect
│   ├── SocialIcons.tsx          # Social media icons
│   ├── Collapsible.tsx
│   ├── ExternalLink.tsx
│   ├── HapticTab.tsx
│   └── ui/                      # Platform-specific components
│
├── constants/                    # App constants
│   └── Colors.ts                # Color theme definitions
│
├── firebase/                     # Firebase configuration
│   ├── config.ts                # TypeScript config
│   ├── config.mjs               # ES Module config
│   ├── auth.js                  # Authentication functions
│   └── database.rules.json      # Firebase security rules
│
├── hooks/                        # Custom React hooks
│   ├── useColorScheme.ts        # Theme detection hook
│   ├── useColorScheme.web.ts    # Web theme detection
│   ├── useThemeColor.ts         # Theme color selection
│   └── useCartCount.ts          # Cart item counter
│
├── assets/                       # Static assets
│   ├── fonts/                   # Custom fonts
│   └── images/                  # App images
│
├── scripts/                      # Build and setup scripts
│   ├── initializeData.js        # Initialize Firebase data
│   ├── initializeData.mjs       # Initialize data (ES Module)
│   └── reset-project.js         # Reset project state
│
├── app.json                      # Expo app configuration
├── package.json                  # Dependencies
├── tsconfig.json                 # TypeScript configuration
└── eslint.config.js             # ESLint configuration
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** v16+ or higher
- **npm** or **yarn** package manager
- **Expo CLI**: `npm install -g expo-cli`
- Mobile device or emulator for testing

### Installation

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure Firebase**
   - Update Firebase credentials in `firebase/config.ts`
   - Add your Firebase project configuration
   - Set up Firebase authentication and database
   - Update security rules in `firebase/database.rules.json`

3. **Initialize Database** (Optional)
   ```bash
   npm run initialize-data
   ```

### Running the App

```bash
# Start Expo development server
npm start

# Run on iOS simulator
npm run ios

# Run on Android emulator
npm run android

# Run on web
npm run web

# Reset project to initial state
npm run reset-project
```

## 🔐 Environment Setup

Create or update your `firebase/config.ts` with your Firebase credentials:

```typescript
import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getDatabase } from 'firebase/database';

const firebaseConfig = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_AUTH_DOMAIN',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_STORAGE_BUCKET',
  messagingSenderId: 'YOUR_MESSAGING_SENDER_ID',
  appId: 'YOUR_APP_ID',
  databaseURL: 'YOUR_DATABASE_URL',
};

const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
export const database = getDatabase(app);
```

## 🎨 Theming

The app supports adaptive theming with light and dark modes. Theme colors are managed through:
- `constants/Colors.ts` - Color definitions
- `useThemeColor.ts` - Hook for accessing theme colors
- `ThemedText.tsx` & `ThemedView.tsx` - Themed components

## 🗂 Navigation Structure

- **Authentication Flow**: Landing → Login/Signup
- **Main App**: Tab navigation (Home, Cart, Favorites, About, Profile)
- **Admin**: Dashboard (admin-only access)
- **Modal Screens**: Contact, Promotions, Gallery, Reviews

## 🔄 Data Flow

1. User authenticates via Firebase Auth
2. User data stored in Firebase Realtime Database
3. Menu items loaded from database
4. Cart managed locally and synced to Firebase
5. Orders processed and tracked in database

## 📝 Available npm Scripts

```bash
npm start              # Start development server
npm run ios           # Run on iOS simulator
npm run android       # Run on Android emulator
npm run web           # Run in web browser
npm run reset-project # Reset to blank project
npm run initialize-data # Initialize Firebase data
```

## 🛡 Security

- Firebase Authentication for user login
- Database security rules to protect user data
- Secure password requirements for signup
- Admin role-based access control

## 🤝 Contributing

1. Follow the existing code structure and patterns
2. Use TypeScript for all new files
3. Test changes on both Android and iOS
4. Keep components reusable and documented
5. Use meaningful commit messages

## 📚 Documentation

- [Expo Documentation](https://docs.expo.dev)
- [React Native Documentation](https://reactnative.dev)
- [Firebase Documentation](https://firebase.google.com/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)

## 📝 License

This project is created for educational purposes as part of a 6th semester React Native course project.

## 👥 Contact & Support

For support or issues:
- Use the in-app contact feature (Contact screen)
- Check the promotions page for updates
- Review the admin dashboard for system status

---

**Project**: BurgaBliss  
**Version**: 1.0.0  
**Created**: 6th Semester Project  
**Framework**: React Native (Expo)  
**Language**: TypeScript  
**Platform**: iOS | Android | Web
