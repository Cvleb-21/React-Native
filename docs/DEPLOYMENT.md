# Deployment Guide

## Overview

This guide provides comprehensive instructions for building, testing, and deploying the App1 React Native application to various platforms including iOS App Store, Google Play Store, and web hosting platforms.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Build Configuration](#build-configuration)
- [iOS Deployment](#ios-deployment)
- [Android Deployment](#android-deployment)
- [Web Deployment](#web-deployment)
- [Expo Application Services (EAS)](#expo-application-services-eas)
- [CI/CD Pipeline](#cicd-pipeline)
- [Environment Management](#environment-management)
- [Testing Deployment](#testing-deployment)
- [Monitoring and Analytics](#monitoring-and-analytics)
- [Troubleshooting](#troubleshooting)

## Prerequisites

### Development Environment

| Requirement | iOS | Android | Web |
|-------------|-----|---------|-----|
| **macOS** | Required | Optional | Optional |
| **Xcode** | Required | - | - |
| **Android Studio** | - | Required | - |
| **Expo CLI** | Required | Required | Required |
| **EAS CLI** | Recommended | Recommended | Recommended |

### Accounts and Certificates

#### iOS Deployment
- **Apple Developer Account** ($99/year)
- **iOS Distribution Certificate**
- **App Store Provisioning Profile**
- **App Store Connect Access**

#### Android Deployment
- **Google Play Console Account** ($25 one-time)
- **Google Play App Signing**
- **Upload Key and Keystore**

#### Web Deployment
- **Hosting Service Account** (Netlify, Vercel, etc.)
- **Domain Registration** (optional)

### Tools Installation

```bash
# Install EAS CLI globally
npm install -g @expo/eas-cli

# Login to Expo account
eas login

# Verify installation
eas --version
```

## Build Configuration

### EAS Build Configuration

Create `eas.json` in the project root:

```json
{
  "cli": {
    "version": ">= 5.2.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "ios": {
        "resourceClass": "m-medium"
      },
      "android": {
        "resourceClass": "medium"
      }
    },
    "preview": {
      "distribution": "internal",
      "ios": {
        "resourceClass": "m-medium",
        "simulator": true
      },
      "android": {
        "resourceClass": "medium",
        "buildType": "apk"
      }
    },
    "production": {
      "ios": {
        "resourceClass": "m-medium"
      },
      "android": {
        "resourceClass": "medium"
      }
    }
  },
  "submit": {
    "production": {
      "ios": {
        "appleId": "your-apple-id@example.com",
        "ascAppId": "your-app-store-connect-app-id"
      },
      "android": {
        "serviceAccountKeyPath": "./google-service-account.json",
        "track": "production"
      }
    }
  }
}
```

### App Configuration Updates

Update `app.json` for production:

```json
{
  "expo": {
    "name": "App1",
    "slug": "app1",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "newArchEnabled": true,
    "splash": {
      "image": "./assets/splash-icon.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.yourcompany.app1",
      "buildNumber": "1"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "package": "com.yourcompany.app1",
      "versionCode": 1
    },
    "web": {
      "favicon": "./assets/favicon.png",
      "bundler": "metro"
    },
    "extra": {
      "eas": {
        "projectId": "your-eas-project-id"
      }
    }
  }
}
```

## iOS Deployment

### Prerequisites Setup

#### 1. Apple Developer Account Setup

1. **Enroll in Apple Developer Program:**
   - Visit [developer.apple.com](https://developer.apple.com)
   - Pay annual fee ($99)
   - Complete enrollment process

2. **Create App Store Connect App:**
   - Login to [App Store Connect](https://appstoreconnect.apple.com)
   - Create new app with unique bundle identifier
   - Fill in app metadata

#### 2. Certificates and Provisioning

```bash
# Generate and download certificates automatically
eas credentials

# Or manage manually through Apple Developer Portal
```

### Build Process

#### 1. Development Build

```bash
# Build for iOS Simulator
eas build --platform ios --profile development

# Build for physical device testing
eas build --platform ios --profile preview
```

#### 2. Production Build

```bash
# Build for App Store submission
eas build --platform ios --profile production
```

#### 3. Build Status Monitoring

```bash
# Check build status
eas build:list

# View build details
eas build:view [build-id]
```

### App Store Submission

#### 1. Automated Submission

```bash
# Submit to App Store Connect
eas submit --platform ios --profile production
```

#### 2. Manual Submission

1. **Download IPA file** from EAS Build
2. **Upload to App Store Connect:**
   - Use Xcode or Application Loader
   - Upload the .ipa file
3. **Configure App Store Listing:**
   - App description and keywords
   - Screenshots and app preview
   - Pricing and availability
4. **Submit for Review:**
   - Complete app information
   - Submit for Apple review

#### 3. App Store Metadata

```json
{
  "ios": {
    "appStoreUrl": "https://apps.apple.com/app/id1234567890",
    "category": "Utilities",
    "keywords": ["react native", "expo", "mobile app"],
    "description": "Your app description here",
    "releaseNotes": "Initial release with core functionality"
  }
}
```

### iOS Deployment Checklist

- [ ] App Store Connect app created
- [ ] Bundle identifier configured
- [ ] Distribution certificate valid
- [ ] Provisioning profile configured
- [ ] App icons and splash screens added
- [ ] App Store metadata completed
- [ ] Privacy policy URL provided (if required)
- [ ] App reviewed and approved by Apple

## Android Deployment

### Prerequisites Setup

#### 1. Google Play Console Setup

1. **Create Developer Account:**
   - Visit [Google Play Console](https://play.google.com/console)
   - Pay one-time fee ($25)
   - Complete registration

2. **Create Application:**
   - Create new app in Play Console
   - Configure app details and content rating

#### 2. Signing Key Setup

```bash
# Generate upload key (if not using Google Play App Signing)
keytool -genkeypair -v -storetype PKCS12 -keystore upload-keystore.p12 -alias upload -keyalg RSA -keysize 2048 -validity 10000

# Configure EAS with keystore
eas credentials
```

### Build Process

#### 1. Development Build

```bash
# Build APK for testing
eas build --platform android --profile preview
```

#### 2. Production Build

```bash
# Build AAB for Play Store
eas build --platform android --profile production
```

### Google Play Store Submission

#### 1. Automated Submission

```bash
# Submit to Google Play Console
eas submit --platform android --profile production
```

#### 2. Manual Submission

1. **Download AAB file** from EAS Build
2. **Upload to Play Console:**
   - Go to Release Management
   - Upload Android App Bundle
3. **Configure Store Listing:**
   - App description and screenshots
   - Content rating and target audience
   - Pricing and distribution
4. **Submit for Review:**
   - Complete release information
   - Submit for Google review

#### 3. Play Store Metadata

```json
{
  "android": {
    "playStoreUrl": "https://play.google.com/store/apps/details?id=com.yourcompany.app1",
    "category": "TOOLS",
    "contentRating": "Everyone",
    "description": "Your app description here",
    "releaseNotes": {
      "en-US": "Initial release with core functionality"
    }
  }
}
```

### Android Deployment Checklist

- [ ] Google Play Console account created
- [ ] App created in Play Console
- [ ] Upload key configured
- [ ] App icons and screenshots added
- [ ] Store listing completed
- [ ] Content rating obtained
- [ ] Privacy policy URL provided
- [ ] App reviewed and approved by Google

## Web Deployment

### Build Configuration

#### 1. Web-specific Settings

Update `app.json` for web deployment:

```json
{
  "expo": {
    "web": {
      "favicon": "./assets/favicon.png",
      "bundler": "metro",
      "output": "static",
      "lang": "en"
    }
  }
}
```

#### 2. Build for Web

```bash
# Build web version
npx expo export --platform web

# Build optimized for production
npx expo export --platform web --minify
```

### Hosting Options

#### 1. Netlify Deployment

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Build and deploy
npx expo export --platform web
netlify deploy --dir=dist --prod
```

**netlify.toml Configuration:**
```toml
[build]
  command = "npx expo export --platform web"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

#### 2. Vercel Deployment

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
npx expo export --platform web
vercel --prod
```

**vercel.json Configuration:**
```json
{
  "buildCommand": "npx expo export --platform web",
  "outputDirectory": "dist",
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ]
}
```

#### 3. GitHub Pages Deployment

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build for web
      run: npx expo export --platform web
    
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
```

### Web Deployment Checklist

- [ ] Web build configuration completed
- [ ] Hosting platform selected
- [ ] Domain configured (if custom domain)
- [ ] SSL certificate enabled
- [ ] Performance optimizations applied
- [ ] SEO metadata configured
- [ ] Analytics tracking implemented

## Expo Application Services (EAS)

### EAS Setup

#### 1. Project Configuration

```bash
# Initialize EAS in project
eas init

# Configure build profiles
eas build:configure
```

#### 2. EAS Project Management

```bash
# View project info
eas project:info

# Update project settings
eas project:init
```

### EAS Build

#### Build Profiles

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {}
  }
}
```

#### Build Commands

```bash
# Build all platforms
eas build --platform all --profile production

# Build specific platform
eas build --platform ios --profile production

# Build with local credentials
eas build --platform ios --local
```

### EAS Submit

#### Submission Configuration

```json
{
  "submit": {
    "production": {
      "ios": {
        "appleId": "your-apple-id@example.com",
        "ascAppId": "1234567890",
        "appleTeamId": "ABCDEF1234"
      },
      "android": {
        "serviceAccountKeyPath": "./google-service-account.json",
        "track": "production"
      }
    }
  }
}
```

#### Submit to Stores

```bash
# Submit to both stores
eas submit --platform all --profile production

# Submit to specific store
eas submit --platform ios --profile production
```

### EAS Update (Over-the-Air Updates)

#### Setup EAS Update

```bash
# Configure EAS Update
eas update:configure

# Publish update
eas update --branch production --message "Bug fixes and improvements"
```

#### Update Configuration

```json
{
  "expo": {
    "updates": {
      "url": "https://u.expo.dev/your-project-id"
    }
  }
}
```

## CI/CD Pipeline

### GitHub Actions Workflow

```yaml
# .github/workflows/build-and-deploy.yml
name: Build and Deploy

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Run linting
      run: npm run lint

  build-ios:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Setup EAS
      uses: expo/expo-github-action@v8
      with:
        eas-version: latest
        token: ${{ secrets.EXPO_TOKEN }}
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build iOS
      run: eas build --platform ios --profile production --non-interactive

  build-android:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Setup EAS
      uses: expo/expo-github-action@v8
      with:
        eas-version: latest
        token: ${{ secrets.EXPO_TOKEN }}
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build Android
      run: eas build --platform android --profile production --non-interactive
```

### Environment Variables

```bash
# Required secrets in CI/CD
EXPO_TOKEN=your-expo-access-token
APPLE_ID=your-apple-id@example.com
APPLE_APP_SPECIFIC_PASSWORD=your-app-specific-password
GOOGLE_SERVICE_ACCOUNT_KEY=base64-encoded-service-account-json
```

## Environment Management

### Environment Configuration

#### 1. Environment Files

```bash
# .env.development
NODE_ENV=development
API_BASE_URL=http://localhost:3000
DEBUG_MODE=true

# .env.staging
NODE_ENV=staging
API_BASE_URL=https://api-staging.example.com
DEBUG_MODE=false

# .env.production
NODE_ENV=production
API_BASE_URL=https://api.example.com
DEBUG_MODE=false
```

#### 2. App Configuration

```javascript
// config/environment.js
import Constants from 'expo-constants';

const ENV = {
  development: {
    apiUrl: 'http://localhost:3000',
    debugMode: true,
  },
  staging: {
    apiUrl: 'https://api-staging.example.com',
    debugMode: false,
  },
  production: {
    apiUrl: 'https://api.example.com',
    debugMode: false,
  },
};

const getEnvVars = (env = Constants.releaseChannel) => {
  if (__DEV__) {
    return ENV.development;
  } else if (env === 'staging') {
    return ENV.staging;
  } else {
    return ENV.production;
  }
};

export default getEnvVars;
```

### Release Channels

#### EAS Update Channels

```bash
# Create release channels
eas channel:create staging
eas channel:create production

# Publish to specific channel
eas update --branch staging --message "Staging release"
eas update --branch production --message "Production release"
```

## Testing Deployment

### Pre-deployment Testing

#### 1. Build Testing

```bash
# Test development build
eas build --platform all --profile development

# Test on physical devices
# iOS: Install via TestFlight
# Android: Install APK directly
```

#### 2. Store Testing

```bash
# iOS: TestFlight Beta Testing
eas submit --platform ios --profile preview

# Android: Internal Testing Track
eas submit --platform android --profile preview
```

### Post-deployment Verification

#### 1. Functionality Testing

- [ ] App launches successfully
- [ ] All features work as expected
- [ ] Performance meets requirements
- [ ] No critical bugs present

#### 2. Store Listing Verification

- [ ] App appears in search results
- [ ] Screenshots and descriptions accurate
- [ ] Download and installation work
- [ ] App ratings and reviews monitored

## Monitoring and Analytics

### Crash Reporting

#### Sentry Integration

```bash
# Install Sentry
npm install @sentry/react-native

# Configure Sentry
# app.json
{
  "expo": {
    "plugins": [
      [
        "@sentry/react-native/expo",
        {
          "organization": "your-org",
          "project": "your-project"
        }
      ]
    ]
  }
}
```

### Performance Monitoring

#### 1. Expo Analytics

```javascript
// Track app usage
import { Analytics } from 'expo';

Analytics.logEvent('app_opened', {
  platform: Platform.OS,
  version: Constants.nativeAppVersion,
});
```

#### 2. Custom Analytics

```javascript
// Custom event tracking
const trackUserAction = (action, properties) => {
  // Send to analytics service
  console.log('User action:', action, properties);
};
```

### App Store Monitoring

#### 1. App Store Connect

- Monitor download metrics
- Track user ratings and reviews
- Analyze crash reports
- Review performance metrics

#### 2. Google Play Console

- Monitor install metrics
- Track user feedback
- Analyze crash reports
- Review performance data

## Troubleshooting

### Common Build Issues

#### 1. iOS Build Failures

```bash
# Certificate issues
eas credentials --platform ios

# Xcode version issues
# Update to latest Xcode version

# Dependency issues
npm install
npx pod-install ios
```

#### 2. Android Build Failures

```bash
# Keystore issues
eas credentials --platform android

# Gradle issues
cd android && ./gradlew clean && cd ..

# Dependency issues
npm install
```

### Submission Issues

#### 1. iOS Submission Problems

- **Binary Rejected:** Check Apple guidelines compliance
- **Metadata Issues:** Verify app description and keywords
- **Icon Issues:** Ensure icons meet Apple requirements

#### 2. Android Submission Problems

- **Content Policy:** Review Google Play policies
- **Target SDK:** Ensure target SDK version compliance
- **Permissions:** Justify required permissions

### Performance Issues

#### 1. Bundle Size

```bash
# Analyze bundle size
npx expo export --dump-assetmap

# Optimize imports
# Use tree shaking
# Remove unused dependencies
```

#### 2. Runtime Performance

```javascript
// Profile component renders
import { Profiler } from 'react';

<Profiler id="App" onRender={onRenderCallback}>
  <App />
</Profiler>
```

## Deployment Checklist

### Pre-deployment

- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Version numbers updated
- [ ] Changelog updated
- [ ] Environment variables configured
- [ ] Build configuration verified

### iOS Deployment

- [ ] Apple Developer account active
- [ ] Certificates and provisioning profiles valid
- [ ] App Store Connect app configured
- [ ] Build uploaded and processed
- [ ] TestFlight testing completed
- [ ] App Store submission approved

### Android Deployment

- [ ] Google Play Console account active
- [ ] Upload key configured
- [ ] Play Console app configured
- [ ] Build uploaded and processed
- [ ] Internal testing completed
- [ ] Play Store submission approved

### Web Deployment

- [ ] Build optimized for production
- [ ] Hosting platform configured
- [ ] Domain and SSL configured
- [ ] Performance optimized
- [ ] SEO configured
- [ ] Analytics implemented

### Post-deployment

- [ ] App functionality verified
- [ ] Performance monitoring active
- [ ] Crash reporting configured
- [ ] User feedback monitored
- [ ] Analytics tracking verified
- [ ] Documentation updated

---

This deployment guide should be updated regularly to reflect changes in platform requirements, tooling updates, and best practices. Regular review ensures successful deployments and maintains high app quality standards.