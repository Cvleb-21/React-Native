# Development Guide

## Overview

This guide provides comprehensive information for developers working on the App1 React Native application. It covers setup, development workflow, coding standards, testing, and contribution guidelines.

## Table of Contents

- [Development Environment Setup](#development-environment-setup)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Debugging](#debugging)
- [Performance Optimization](#performance-optimization)
- [Contribution Guidelines](#contribution-guidelines)
- [Common Issues](#common-issues)

## Development Environment Setup

### Prerequisites

#### Required Software

| Software | Version | Purpose | Installation |
|----------|---------|---------|--------------|
| **Node.js** | 18+ | JavaScript runtime | [Download](https://nodejs.org/) |
| **npm** | 9+ | Package manager | Included with Node.js |
| **Git** | Latest | Version control | [Download](https://git-scm.com/) |
| **Expo CLI** | Latest | Development tools | `npm install -g @expo/cli` |

#### Platform-Specific Requirements

##### iOS Development
- **macOS** (required for iOS development)
- **Xcode** 14+ with iOS SDK
- **iOS Simulator** (included with Xcode)
- **CocoaPods** (if using bare workflow): `sudo gem install cocoapods`

##### Android Development
- **Android Studio** with Android SDK
- **Android Virtual Device (AVD)** or physical device
- **Java Development Kit (JDK)** 11+

##### Web Development
- **Modern browser** (Chrome, Firefox, Safari, Edge)
- No additional setup required

### Environment Variables

Create a `.env` file in the project root (if needed):

```bash
# .env
NODE_ENV=development
EXPO_DEBUG=true

# API Configuration (when needed)
# API_BASE_URL=http://localhost:3000
# API_KEY=your_api_key_here
```

### IDE Setup

#### Recommended: Visual Studio Code

**Essential Extensions:**
```json
{
  "recommendations": [
    "ms-vscode.vscode-typescript-next",
    "bradlc.vscode-tailwindcss",
    "esbenp.prettier-vscode",
    "ms-vscode.vscode-eslint",
    "expo.vscode-expo-tools",
    "ms-vscode.vscode-react-native"
  ]
}
```

**Settings Configuration:**
```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "emmet.includeLanguages": {
    "javascript": "javascriptreact"
  },
  "typescript.preferences.importModuleSpecifier": "relative"
}
```

#### Alternative: Other IDEs

- **WebStorm:** Full React Native support
- **Atom:** With React Native packages
- **Vim/Neovim:** With appropriate plugins

## Getting Started

### Project Setup

1. **Clone the Repository:**
   ```bash
   git clone <repository-url>
   cd App1
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Verify Installation:**
   ```bash
   npx expo --version
   ```

4. **Start Development Server:**
   ```bash
   npm start
   ```

### First Run

#### Using Expo Go (Recommended for beginners)

1. **Install Expo Go:**
   - iOS: [App Store](https://apps.apple.com/app/expo-go/id982107779)
   - Android: [Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent)

2. **Run the App:**
   ```bash
   npm start
   ```

3. **Scan QR Code:**
   - Use Expo Go app to scan the QR code
   - App will load on your device

#### Using Simulators/Emulators

1. **iOS Simulator:**
   ```bash
   npm run ios
   ```

2. **Android Emulator:**
   ```bash
   npm run android
   ```

3. **Web Browser:**
   ```bash
   npm run web
   ```

## Development Workflow

### Branch Strategy

#### Git Flow Model

```
main (production)
├── develop (integration)
│   ├── feature/component-updates
│   ├── feature/new-screen
│   └── hotfix/critical-bug
└── release/v1.1.0
```

#### Branch Naming Convention

- **Features:** `feature/description-of-feature`
- **Bug fixes:** `bugfix/description-of-fix`
- **Hotfixes:** `hotfix/critical-issue-description`
- **Releases:** `release/version-number`

### Development Process

#### 1. Create Feature Branch

```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
```

#### 2. Development Cycle

```bash
# Make changes
npm start                    # Start development server
# Test your changes

# Commit changes
git add .
git commit -m "feat: add new component"
```

#### 3. Pre-commit Checklist

- [ ] Code follows style guidelines
- [ ] All tests pass
- [ ] No console.log statements in production code
- [ ] Components are properly documented
- [ ] Performance impact considered

#### 4. Submit Pull Request

```bash
git push origin feature/your-feature-name
# Create PR through GitHub/GitLab interface
```

### Code Review Process

#### Review Checklist

**Functionality:**
- [ ] Code works as intended
- [ ] Edge cases handled
- [ ] Error handling implemented
- [ ] Performance implications considered

**Code Quality:**
- [ ] Follows coding standards
- [ ] Proper component structure
- [ ] Appropriate comments and documentation
- [ ] No code duplication

**Testing:**
- [ ] Tests written and passing
- [ ] Manual testing completed
- [ ] Cross-platform compatibility verified

## Coding Standards

### JavaScript/React Native Standards

#### File Organization

```javascript
// 1. React and React Native imports
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet } from 'react-native';

// 2. Third-party library imports
import { StatusBar } from 'expo-status-bar';

// 3. Local imports
import CustomComponent from './CustomComponent';
import { apiService } from '../services/api';

// 4. Component definition
export default function MyComponent() {
  // Component logic
}

// 5. Styles (at the bottom)
const styles = StyleSheet.create({
  // Styles here
});
```

#### Naming Conventions

```javascript
// Components: PascalCase
const UserProfile = () => {};

// Functions: camelCase
const calculateTotal = () => {};

// Constants: UPPER_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com';

// Files: PascalCase for components, camelCase for utilities
// UserProfile.js, apiService.js
```

#### Component Structure

```javascript
export default function MyComponent({ prop1, prop2 }) {
  // 1. Hooks (state, effects, etc.)
  const [state, setState] = useState(null);
  
  useEffect(() => {
    // Side effects
  }, []);

  // 2. Event handlers
  const handlePress = () => {
    // Handler logic
  };

  // 3. Computed values
  const computedValue = useMemo(() => {
    return someExpensiveCalculation();
  }, [dependencies]);

  // 4. Early returns
  if (loading) {
    return <LoadingSpinner />;
  }

  // 5. Main render
  return (
    <View style={styles.container}>
      {/* JSX content */}
    </View>
  );
}
```

### Styling Standards

#### StyleSheet Best Practices

```javascript
const styles = StyleSheet.create({
  // Use descriptive names
  container: {
    flex: 1,
    backgroundColor: '#ffffff',
  },
  
  // Group related styles
  titleText: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#333333',
  },
  
  // Use consistent spacing
  button: {
    paddingHorizontal: 16,
    paddingVertical: 12,
    marginTop: 8,
  },
});
```

#### Design System

```javascript
// constants/theme.js
export const COLORS = {
  PRIMARY: '#007AFF',
  SECONDARY: '#5856D6',
  SUCCESS: '#34C759',
  ERROR: '#FF3B30',
  WARNING: '#FF9500',
  
  // Semantic colors
  BACKGROUND: '#FFFFFF',
  SURFACE: '#F2F2F7',
  TEXT_PRIMARY: '#000000',
  TEXT_SECONDARY: '#8E8E93',
};

export const SPACING = {
  XS: 4,
  SM: 8,
  MD: 16,
  LG: 24,
  XL: 32,
};

export const TYPOGRAPHY = {
  LARGE_TITLE: { fontSize: 34, fontWeight: 'bold' },
  TITLE_1: { fontSize: 28, fontWeight: 'bold' },
  TITLE_2: { fontSize: 22, fontWeight: 'bold' },
  HEADLINE: { fontSize: 17, fontWeight: '600' },
  BODY: { fontSize: 17, fontWeight: '400' },
  CAPTION: { fontSize: 12, fontWeight: '400' },
};
```

### Error Handling Standards

#### Component Error Boundaries

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback />;
    }

    return this.props.children;
  }
}
```

#### Async Error Handling

```javascript
const fetchData = async () => {
  try {
    setLoading(true);
    const response = await apiService.getData();
    setData(response.data);
  } catch (error) {
    console.error('Failed to fetch data:', error);
    setError('Failed to load data. Please try again.');
  } finally {
    setLoading(false);
  }
};
```

## Testing Guidelines

### Testing Strategy

#### Testing Pyramid

```
┌─────────────────────┐
│   E2E Tests (Few)   │  ← Integration tests
├─────────────────────┤
│ Integration (Some)  │  ← Component integration
├─────────────────────┤
│  Unit Tests (Many)  │  ← Component logic
└─────────────────────┘
```

### Unit Testing

#### Setup Testing Environment

```bash
npm install --save-dev jest @testing-library/react-native
```

#### Test Structure

```javascript
// __tests__/App.test.js
import React from 'react';
import { render, fireEvent, waitFor } from '@testing-library/react-native';
import App from '../App';

describe('App Component', () => {
  beforeEach(() => {
    // Setup before each test
  });

  afterEach(() => {
    // Cleanup after each test
    jest.clearAllMocks();
  });

  it('renders welcome message', () => {
    const { getByText } = render(<App />);
    expect(getByText('Caleb we upp')).toBeTruthy();
  });

  it('handles user interaction', async () => {
    const { getByTestId } = render(<App />);
    const button = getByTestId('test-button');
    
    fireEvent.press(button);
    
    await waitFor(() => {
      expect(getByText('Button pressed')).toBeTruthy();
    });
  });
});
```

#### Testing Best Practices

1. **Test Behavior, Not Implementation:**
   ```javascript
   // ❌ Testing implementation
   expect(component.state.count).toBe(1);
   
   // ✅ Testing behavior
   expect(getByText('Count: 1')).toBeTruthy();
   ```

2. **Use Descriptive Test Names:**
   ```javascript
   // ❌ Unclear
   it('works', () => {});
   
   // ✅ Clear
   it('displays error message when API call fails', () => {});
   ```

3. **Arrange, Act, Assert Pattern:**
   ```javascript
   it('increments counter when button is pressed', () => {
     // Arrange
     const { getByTestId, getByText } = render(<Counter />);
     const button = getByTestId('increment-button');
     
     // Act
     fireEvent.press(button);
     
     // Assert
     expect(getByText('Count: 1')).toBeTruthy();
   });
   ```

### Integration Testing

#### Component Integration

```javascript
// Test component with external dependencies
it('fetches and displays user data', async () => {
  const mockUser = { id: 1, name: 'John Doe' };
  apiService.getUser = jest.fn().mockResolvedValue(mockUser);
  
  const { getByText } = render(<UserProfile userId={1} />);
  
  await waitFor(() => {
    expect(getByText('John Doe')).toBeTruthy();
  });
  
  expect(apiService.getUser).toHaveBeenCalledWith(1);
});
```

### Manual Testing

#### Device Testing Matrix

| Device Type | iOS | Android | Web |
|-------------|-----|---------|-----|
| **Phone** | iPhone 12+ | Pixel 5+ | Chrome/Safari |
| **Tablet** | iPad | Galaxy Tab | Large screens |
| **Simulator** | iOS Simulator | Android Emulator | Browser DevTools |

#### Testing Checklist

- [ ] App launches successfully
- [ ] UI renders correctly on different screen sizes
- [ ] Navigation works smoothly
- [ ] Performance is acceptable
- [ ] No memory leaks
- [ ] Offline behavior (if applicable)
- [ ] Accessibility features work

## Debugging

### Development Tools

#### React Native Debugger

```bash
# Install React Native Debugger
# macOS
brew install --cask react-native-debugger

# Enable debugging in app
# Shake device -> "Debug" -> "Open Debugger"
```

#### Expo DevTools

```bash
# Start with DevTools
npx expo start --dev-client

# Available tools:
# - Element inspector
# - Network inspector
# - Performance monitor
# - Console logs
```

### Debugging Techniques

#### Console Logging

```javascript
// Use different log levels
console.log('Info:', data);
console.warn('Warning:', warning);
console.error('Error:', error);

// Use structured logging
console.log('User action:', {
  action: 'button_press',
  component: 'UserProfile',
  timestamp: Date.now(),
});
```

#### Error Tracking

```javascript
// Add error boundaries for better error tracking
const logError = (error, errorInfo) => {
  console.error('Application Error:', {
    error: error.message,
    stack: error.stack,
    componentStack: errorInfo.componentStack,
  });
  
  // Send to error tracking service in production
  // Sentry.captureException(error);
};
```

#### Performance Debugging

```javascript
// Monitor component renders
const MyComponent = React.memo(({ data }) => {
  console.log('MyComponent rendered with:', data);
  return <View>{/* Component JSX */}</View>;
});

// Profile expensive operations
console.time('expensive-operation');
const result = expensiveFunction();
console.timeEnd('expensive-operation');
```

## Performance Optimization

### Component Performance

#### Optimization Techniques

```javascript
// 1. Use React.memo for pure components
const ExpensiveComponent = React.memo(({ data }) => {
  return <ComplexUI data={data} />;
});

// 2. Optimize re-renders with useCallback
const MyComponent = () => {
  const handlePress = useCallback(() => {
    // Handler logic
  }, [dependencies]);
  
  return <Button onPress={handlePress} />;
};

// 3. Memoize expensive calculations
const MyComponent = ({ items }) => {
  const expensiveValue = useMemo(() => {
    return items.reduce((sum, item) => sum + item.value, 0);
  }, [items]);
  
  return <Text>{expensiveValue}</Text>;
};
```

### Bundle Size Optimization

#### Import Optimization

```javascript
// ❌ Import entire library
import _ from 'lodash';

// ✅ Import only needed functions
import { debounce } from 'lodash/debounce';

// ✅ Use tree shaking
import { debounce } from 'lodash-es';
```

#### Asset Optimization

```javascript
// Optimize image loading
import { Image } from 'expo-image';

const OptimizedImage = ({ source, ...props }) => (
  <Image
    source={source}
    placeholder="blurhash"
    contentFit="cover"
    transition={1000}
    {...props}
  />
);
```

### Memory Management

#### Best Practices

```javascript
// Clean up subscriptions and timers
useEffect(() => {
  const subscription = someService.subscribe(callback);
  const timer = setInterval(updateData, 1000);
  
  return () => {
    subscription.unsubscribe();
    clearInterval(timer);
  };
}, []);

// Avoid memory leaks in async operations
useEffect(() => {
  let isMounted = true;
  
  fetchData().then(data => {
    if (isMounted) {
      setData(data);
    }
  });
  
  return () => {
    isMounted = false;
  };
}, []);
```

## Contribution Guidelines

### Pull Request Process

#### 1. Pre-submission Checklist

- [ ] Code follows project standards
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] No breaking changes (or properly documented)
- [ ] Performance impact considered

#### 2. Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] Cross-platform testing done

## Screenshots (if applicable)
Add screenshots for UI changes

## Additional Notes
Any additional context or notes
```

#### 3. Review Process

1. **Automated Checks:** CI/CD pipeline runs
2. **Code Review:** Team member reviews code
3. **Testing:** QA testing (if applicable)
4. **Approval:** Maintainer approves changes
5. **Merge:** Changes merged to target branch

### Commit Message Format

#### Convention

```
type(scope): description

body (optional)

footer (optional)
```

#### Types

- **feat:** New feature
- **fix:** Bug fix
- **docs:** Documentation changes
- **style:** Code style changes (formatting)
- **refactor:** Code refactoring
- **test:** Adding or updating tests
- **chore:** Maintenance tasks

#### Examples

```bash
feat(auth): add user authentication system

- Implement login/logout functionality
- Add JWT token management
- Include password validation

Closes #123
```

## Common Issues

### Development Issues

#### Metro Bundler Issues

```bash
# Clear Metro cache
npx expo start --clear

# Reset Metro completely
rm -rf node_modules
npm install
npx expo start --clear
```

#### iOS Simulator Issues

```bash
# Reset iOS Simulator
Device -> Erase All Content and Settings

# Rebuild iOS project
cd ios && xcodebuild clean && cd ..
npx expo run:ios
```

#### Android Emulator Issues

```bash
# Cold boot emulator
emulator -avd YourAVD -cold-boot

# Clean Android build
cd android && ./gradlew clean && cd ..
npx expo run:android
```

### Build Issues

#### Dependency Conflicts

```bash
# Check for duplicate dependencies
npm ls

# Fix peer dependency warnings
npm install --legacy-peer-deps

# Update all dependencies
npm update
```

#### Platform-specific Issues

```bash
# iOS build issues
cd ios
pod install --repo-update
cd ..

# Android build issues
cd android
./gradlew clean
cd ..
```

### Runtime Issues

#### JavaScript Errors

```javascript
// Add error boundaries
<ErrorBoundary>
  <YourComponent />
</ErrorBoundary>

// Handle async errors
window.addEventListener('unhandledrejection', event => {
  console.error('Unhandled promise rejection:', event.reason);
});
```

#### Performance Issues

```javascript
// Monitor performance
import { Performance } from 'react-native';

Performance.mark('component-start');
// Component logic
Performance.mark('component-end');
Performance.measure('component-render', 'component-start', 'component-end');
```

## Resources

### Documentation Links

- [React Native Documentation](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [React Documentation](https://reactjs.org/)
- [JavaScript MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

### Community Resources

- [React Native Community](https://github.com/react-native-community)
- [Expo Forums](https://forums.expo.dev/)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/react-native)
- [Reddit r/reactnative](https://www.reddit.com/r/reactnative/)

### Tools and Libraries

- [React Native Directory](https://reactnative.directory/)
- [Expo Snack](https://snack.expo.dev/)
- [React Native Debugger](https://github.com/jhen0409/react-native-debugger)
- [Flipper](https://fbflipper.com/)

---

This development guide should be updated as the project evolves and new practices are adopted. Regular review and updates ensure it remains current and useful for all team members.