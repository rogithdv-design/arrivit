# VIT Smart Shuttle (VIT Bus Tracker)

Mobile & Web application built with **React Native, Expo (SDK 58), TypeScript, and Expo Router** for VIT Vellore campus shuttle route finding, schedule viewing, demo seat booking, and real-time GPS tracking via **Mobile Phone GPS** or **ESP32 + NEO-6M** hardware.

## Features

- **Student / Staff & Admin / Driver Login** with VTOP demo quick-entry
- **Home Dashboard & Searchable Stop Selector** (Main Gate, Main Block, Boys Hostel, Ladies Hostel, PRP, Academic Block, CTE, Sports Complex)
- **Route Finder & Available Shuttles** with direct & connecting shuttle options and status filters
- **Interactive Campus Map & Live Tracking** with OpenStreetMap (Web), `react-native-maps` (Android/iOS), nearest campus stop calculator (`expo-location`), and simulated + live GPS modes
- **Driver / Admin Console (`/admin`)** with Live Phone GPS Broadcasting (`watchPositionAsync`), fleet bus management (Add/Edit/Delete), and Firebase Realtime Database sync
- **Shuttle Schedule, Notifications, Profile, My Bookings & Saved Routes** (persisted via `AsyncStorage`)

## Quick Start

```bash
npm install
npx expo start
```

- Open in **Expo Go** on Android/iOS, or run `npx expo start --web` for browser preview.

## Live Cloud Tracking (Firebase Realtime Database)

1. Create a free **Firebase Realtime Database** in Firebase Console.
2. Copy `.env.example` to `.env` and set `EXPO_PUBLIC_FIREBASE_DB_URL` to your database URL (or paste it directly inside **Admin / Driver → Firebase / Cloud Telemetry URL**).
3. Deploy the web app to **Vercel** (uses `vercel.json` automatically) for an HTTPS link that supports mobile browser GPS.
