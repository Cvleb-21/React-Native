# App1 - React Native Expo Application

## Overview

App1 is a React Native application built with Expo SDK 52. This is a cross-platform mobile application that runs on iOS, Android, and web platforms. The application provides a simple, clean interface with modern React Native components.

## 🚀 Features

- Cross-platform compatibility (iOS, Android, Web)
- Modern React Native architecture
- Expo SDK integration
- Clean and responsive UI design
- Status bar management
- Adaptive icons for different platforms

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- [Node.js](https://nodejs.org/) (version 18 or higher)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [Expo CLI](https://docs.expo.dev/get-started/installation/)
- For iOS development: [Xcode](https://developer.apple.com/xcode/) (macOS only)
- For Android development: [Android Studio](https://developer.android.com/studio)

## 🛠 Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd App1
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

## 🏃‍♂️ Running the Application

### Development Mode

Start the Expo development server:
```bash
npm start
# or
expo start
```

### Platform-Specific Commands

#### iOS
```bash
npm run ios
# or
expo start --ios
```

#### Android
```bash
npm run android
# or
expo start --android
```

#### Web
```bash
npm run web
# or
expo start --web
```

## 📱 Project Structure

```
App1/
├── App.js                 # Main application component
├── index.js              # Application entry point
├── app.json              # Expo configuration
├── package.json          # Dependencies and scripts
├── assets/               # Static assets
│   ├── icon.png         # App icon
│   ├── splash-icon.png  # Splash screen icon
│   ├── adaptive-icon.png # Android adaptive icon
│   └── favicon.png      # Web favicon
└── README.md            # This file
```

## 🧩 Components

### App Component

The main application component that renders the primary user interface.

**Location:** `App.js`

**Description:** The root component of the application that provides the main container and displays the welcome message.

**Props:** None

**Usage:**
```javascript
import App from './App';
// App is automatically registered as the root component
```

## 📚 API Reference

### Main Application Functions

#### `App()`

The main functional component that renders the application UI.

**Returns:** `JSX.Element` - The main application view

**Example:**
```javascript
export default function App() {
  return (
    <View style={styles.container}>
      <Text>Caleb we upp</Text>
      <StatusBar style="auto" />
    </View>
  );
}
```

### Styles

#### `styles.container`

Main container style for the application layout.

**Properties:**
- `flex: 1` - Takes full available space
- `backgroundColor: '#fff'` - White background
- `alignItems: 'center'` - Center items horizontally
- `justifyContent: 'center'` - Center items vertically

## 🎨 Styling

The application uses React Native's StyleSheet for styling components. The main styles are defined in the `styles` object within `App.js`.

### Color Scheme
- Background: `#ffffff` (White)
- Text: Default system colors

## 🔧 Configuration

### Expo Configuration (`app.json`)

The application is configured through the `app.json` file with the following settings:

- **Name:** App1
- **Version:** 1.0.0
- **Orientation:** Portrait
- **New Architecture:** Enabled
- **Platforms:** iOS, Android, Web

### Platform-Specific Settings

#### iOS
- Tablet support enabled
- Uses standard icon configuration

#### Android
- Adaptive icon with white background
- Foreground image: `./assets/adaptive-icon.png`

#### Web
- Custom favicon: `./assets/favicon.png`

## 📦 Dependencies

### Production Dependencies
- `expo`: ~52.0.35 - Expo SDK
- `expo-status-bar`: ~2.0.1 - Status bar component
- `react`: 18.3.1 - React library
- `react-native`: 0.76.7 - React Native framework

### Development Dependencies
- `@babel/core`: ^7.20.0 - Babel compiler

## 🚀 Deployment

### Building for Production

#### iOS
```bash
expo build:ios
```

#### Android
```bash
expo build:android
```

#### Web
```bash
expo build:web
```

### Publishing to Expo
```bash
expo publish
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes
4. Commit your changes: `git commit -m 'Add some feature'`
5. Push to the branch: `git push origin feature-name`
6. Submit a pull request

## 📝 Development Guidelines

- Follow React Native best practices
- Use functional components with hooks
- Maintain consistent code formatting
- Test on multiple platforms before committing
- Update documentation when adding new features

## 🐛 Troubleshooting

### Common Issues

1. **Metro bundler issues:**
   ```bash
   expo start --clear
   ```

2. **iOS simulator not starting:**
   - Ensure Xcode is installed and updated
   - Try resetting the iOS simulator

3. **Android emulator issues:**
   - Check Android Studio setup
   - Verify emulator is running

## 📄 License

This project is licensed under the 0BSD License - see the package.json file for details.

## 📞 Support

For support and questions, please refer to:
- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/)
- [React Documentation](https://reactjs.org/)