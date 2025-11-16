## ### ## **Logging Strategy**

Multi-Level Logging Granularity
Our project uses five distinct log levels to provide appropriate visibility across different scenarios:

DEBUG - Development & Troubleshooting
Used for development and testing to verify code execution and trace program flow. Similar to print statements, these logs help identify where errors might be occurring during development and CI testing.

INFO - User Actions & Business Logic
Tracks user interactions and successful operations throughout the application. This includes authentication flows and navigation.

WARN - Expected Errors & Handled Situations
Records situations that are anticipated, such as missing device features (no camera available), validation failures, or performance issues where the app can continue functioning.

ERROR - Unexpected Failures & System Issues
Captures genuine errors that shouldn't occur under normal circumstances, such as database connection issues and unexpected authentication problems that require investigation.

FATAL - Critical System Crashes
Reserved for catastrophic failures where the application cannot continue running.

## **Logging Framework: React Native Logs**

https://www.npmjs.com/package/react-native-logs

We selected React Native Logs because it provides a simple, dependency-free solution specifically designed for React Native environments. Unlike Node.js-based loggers, it offers Winston-like functionality without Node.js dependencies. 

**Logging Console: Sentry**

We chose Sentry as our logging console because it offers a free tier suitable for academic projects, provides real-time event monitoring, and features a specific React Native SDK with optimized performance and native crash reporting for both iOS and Android. As an open-source platform, it also provides the flexibility to self-host in the future if needed. Key benefits include its React Native-specific SDK with mobile-optimized performance, real-time visibility with immediate event tracking, detailed native crash reporting for both platforms, comprehensive error display with complete context including stack traces and breadcrumbs, and advanced tracking capabilities for user sessions, release monitoring, and performance metrics.


## **Recent CI**

https://github.com/CSCI-40500-Fall-2025/SWE-G2/actions/runs/19400030791/job/55506236966

## **Permalinks to logging statements in code**

Camera Screen
https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/cf177cf2c041fa7c5846770b28d0acf2617525c2/Capture/src/screens/CameraScreen.tsx
Sign In Screen 
https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/cf177cf2c041fa7c5846770b28d0acf2617525c2/Capture/src/components/SignIn.tsx
Sign Up Screen
https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/cf177cf2c041fa7c5846770b28d0acf2617525c2/Capture/src/components/SignUp.tsx
Friends Screen
https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/cf177cf2c041fa7c5846770b28d0acf2617525c2/Capture/src/screens/Friends.tsx

## **URL of your logging console. **

https://sentry.io
To access the logging console, you need to be invited to the project via email.
