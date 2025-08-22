# API Reference

## Overview

This document provides a comprehensive reference for all public APIs, functions, and exported modules in the App1 React Native application.

## Table of Contents

- [Components](#components)
- [Modules](#modules)
- [Styling APIs](#styling-apis)
- [Configuration APIs](#configuration-apis)
- [Platform APIs](#platform-apis)

## Components

### App

**File:** `App.js`  
**Type:** React Functional Component  
**Export Type:** Default Export

#### Signature

```typescript
function App(): JSX.Element
```

#### Description

The main application component that renders the root user interface.

#### Parameters

None

#### Returns

- **Type:** `JSX.Element`
- **Description:** The rendered React Native view hierarchy

#### Example

```javascript
import App from './App';

// Usage in index.js
registerRootComponent(App);

// Usage in testing
import { render } from '@testing-library/react-native';
const { getByText } = render(<App />);
```

#### Dependencies

| Dependency | Source | Purpose |
|------------|--------|---------|
| `StatusBar` | `expo-status-bar` | Status bar management |
| `StyleSheet` | `react-native` | Style definitions |
| `Text` | `react-native` | Text rendering |
| `View` | `react-native` | Container component |

#### Component Tree

```
App
├── View (container)
│   ├── Text ("Caleb we upp")
│   └── StatusBar (style="auto")
```

## Modules

### Entry Point Module

**File:** `index.js`  
**Type:** Registration Module  
**Export Type:** None (Side effects only)

#### Functions

##### registerRootComponent()

**Source:** `expo`  
**Usage:** `registerRootComponent(App)`

#### Description

Registers the main App component with Expo's component system.

#### Parameters

- **component** (`React.ComponentType`): The root component to register

#### Side Effects

- Registers the component with AppRegistry
- Sets up environment for Expo Go and native builds
- Configures platform-specific initialization

#### Example

```javascript
import { registerRootComponent } from 'expo';
import App from './App';

// Register App as the root component
registerRootComponent(App);
```

## Styling APIs

### styles

**File:** `App.js`  
**Type:** StyleSheet Object  
**Export Type:** Internal (not exported)

#### Signature

```typescript
const styles: {
  container: ViewStyle;
}
```

#### Properties

##### container

**Type:** `ViewStyle`

```javascript
{
  flex: 1,
  backgroundColor: '#fff',
  alignItems: 'center',
  justifyContent: 'center',
}
```

| Property | Type | Value | Description |
|----------|------|--------|-------------|
| `flex` | `number` | `1` | Flex grow factor |
| `backgroundColor` | `string` | `'#fff'` | Background color (white) |
| `alignItems` | `'center'` | `'center'` | Cross-axis alignment |
| `justifyContent` | `'center'` | `'center'` | Main-axis alignment |

#### Usage

```javascript
<View style={styles.container}>
  {/* Content */}
</View>
```

#### Customization Examples

```javascript
// Custom background color
const customStyles = StyleSheet.create({
  container: {
    ...styles.container,
    backgroundColor: '#f5f5f5',
  },
});

// Additional properties
const extendedStyles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
    padding: 20,
    margin: 10,
  },
});
```

## Configuration APIs

### Expo Configuration

**File:** `app.json`  
**Type:** JSON Configuration  
**Schema:** Expo App Configuration

#### Structure

```json
{
  "expo": {
    "name": "string",
    "slug": "string", 
    "version": "string",
    "orientation": "portrait" | "landscape" | "default",
    "icon": "string",
    "userInterfaceStyle": "light" | "dark" | "automatic",
    "newArchEnabled": boolean,
    "splash": SplashConfig,
    "ios": IOSConfig,
    "android": AndroidConfig,
    "web": WebConfig
  }
}
```

#### Configuration Properties

##### Main Configuration

| Property | Type | Value | Description |
|----------|------|--------|-------------|
| `name` | `string` | `"App1"` | Display name of the app |
| `slug` | `string` | `"App1"` | URL slug for Expo |
| `version` | `string` | `"1.0.0"` | App version |
| `orientation` | `string` | `"portrait"` | Default orientation |
| `newArchEnabled` | `boolean` | `true` | Enable React Native new architecture |

##### Splash Configuration

```json
{
  "image": "./assets/splash-icon.png",
  "resizeMode": "contain",
  "backgroundColor": "#ffffff"
}
```

##### iOS Configuration

```json
{
  "supportsTablet": true
}
```

##### Android Configuration

```json
{
  "adaptiveIcon": {
    "foregroundImage": "./assets/adaptive-icon.png",
    "backgroundColor": "#ffffff"
  }
}
```

##### Web Configuration

```json
{
  "favicon": "./assets/favicon.png"
}
```

### Package Configuration

**File:** `package.json`  
**Type:** NPM Package Configuration

#### Scripts API

```json
{
  "start": "expo start",
  "android": "expo start --android", 
  "ios": "expo start --ios",
  "web": "expo start --web"
}
```

#### Usage

```bash
# Start development server
npm start

# Start on specific platform
npm run android
npm run ios  
npm run web
```

## Platform APIs

### React Native Core APIs

The application uses the following React Native APIs:

#### StyleSheet

```javascript
import { StyleSheet } from 'react-native';

// Create optimized styles
const styles = StyleSheet.create({
  container: {
    // Style properties
  }
});
```

#### View

```javascript
import { View } from 'react-native';

// Container component
<View style={styles.container}>
  {/* Children */}
</View>
```

#### Text

```javascript
import { Text } from 'react-native';

// Text display
<Text>Your text content</Text>
```

### Expo APIs

#### StatusBar

```javascript
import { StatusBar } from 'expo-status-bar';

// Auto-styling status bar
<StatusBar style="auto" />

// Manual styling options
<StatusBar style="light" />  // Light content
<StatusBar style="dark" />   // Dark content
<StatusBar style="auto" />   // Automatic based on theme
```

#### registerRootComponent

```javascript
import { registerRootComponent } from 'expo';

// Register main component
registerRootComponent(YourMainComponent);
```

## Error Handling

### Common API Errors

#### Component Registration Errors

```javascript
// ❌ Incorrect usage
registerRootComponent(); // Missing component

// ✅ Correct usage
registerRootComponent(App);
```

#### Styling Errors

```javascript
// ❌ Direct style objects (less performant)
<View style={{
  flex: 1,
  backgroundColor: '#fff'
}}>

// ✅ StyleSheet (optimized)
<View style={styles.container}>
```

## Type Definitions

### TypeScript Support

If using TypeScript, here are the relevant type definitions:

```typescript
// App component
interface AppProps {}
declare const App: React.FC<AppProps>;

// Styles
interface Styles {
  container: ViewStyle;
}

// Configuration
interface ExpoConfig {
  expo: {
    name: string;
    slug: string;
    version: string;
    orientation: 'portrait' | 'landscape' | 'default';
    icon: string;
    userInterfaceStyle: 'light' | 'dark' | 'automatic';
    newArchEnabled: boolean;
    splash: {
      image: string;
      resizeMode: 'contain' | 'cover' | 'stretch';
      backgroundColor: string;
    };
    ios: {
      supportsTablet: boolean;
    };
    android: {
      adaptiveIcon: {
        foregroundImage: string;
        backgroundColor: string;
      };
    };
    web: {
      favicon: string;
    };
  };
}
```

## Migration Guide

### From Class Components

```javascript
// Before (Class Component)
class App extends React.Component {
  render() {
    return (
      <View style={styles.container}>
        <Text>Content</Text>
      </View>
    );
  }
}

// After (Functional Component)
function App() {
  return (
    <View style={styles.container}>
      <Text>Content</Text>
    </View>
  );
}
```

### From Expo SDK 51 to 52

Key changes when upgrading:

1. **New Architecture:** Enable `newArchEnabled: true` in app.json
2. **Dependencies:** Update React Native to 0.76.7
3. **Status Bar:** Continue using `expo-status-bar` package

## Performance Considerations

### Component Optimization

```javascript
// Use React.memo for expensive components
const OptimizedApp = React.memo(App);

// Use StyleSheet.create for better performance
const styles = StyleSheet.create({
  // styles
});
```

### Bundle Optimization

- Use Expo's built-in tree shaking
- Import only needed components: `import { View } from 'react-native'`
- Optimize assets in the `assets/` directory

## Testing APIs

### Component Testing

```javascript
import { render, screen } from '@testing-library/react-native';
import App from './App';

// Test component rendering
test('App renders correctly', () => {
  render(<App />);
  expect(screen.getByText('Caleb we upp')).toBeTruthy();
});

// Test component structure
test('App has correct structure', () => {
  const { UNSAFE_root } = render(<App />);
  expect(UNSAFE_root.findByType('View')).toBeTruthy();
});
```

## Version Information

| Package | Version | API Compatibility |
|---------|---------|-------------------|
| `expo` | ~52.0.35 | Expo SDK 52 |
| `react` | 18.3.1 | React 18 |
| `react-native` | 0.76.7 | RN 0.76 |
| `expo-status-bar` | ~2.0.1 | Expo SDK 52 |