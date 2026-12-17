# Real Estate Listing App

**A real estate app I built with Flutter. It has property listings, map-based browsing, and real-time updates.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Google%20Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Google Maps" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

This is a property marketplace app. Clients rent or purchase properties through verified agents. It supports dual-mode listings (rent & buy). It has advanced search with map integration. It also handles agent-mediated bookings with status tracking.

## Key Features

- **Dual-mode listings** - browse properties for rent and for purchase
- **Advanced search & filters** - narrow listings by price, type, and location
- **Map-based browsing** - Google Maps with geolocation for nearby properties
- **Agent bookings** - appointment scheduling with booking status tracking
- **Real-time updates** - Socket.IO-powered live listing and booking updates
- **Secure API layer** - Dio with interceptors and centralized error handling

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| State management | GetX |
| Networking | Dio (REST APIs) |
| Realtime | Socket.IO client |
| Maps & location | Google Maps Flutter, Geolocator |
| UI | ScreenUtil, Google Fonts, SVG assets |

## Project Structure

```
lib/
  screens/     App screens (listings, search, bookings, …)
  service/     API and socket service layer
  routes/      GetX route definitions
  widget/      Shared widgets
  constant/    App constants
  utils/       Helpers and shared utilities
  initializer.dart   App bootstrap / dependency setup
```

## Getting Started

```bash
git clone https://github.com/erfanworks/real-estate-listing-app.git
cd real-estate-listing-app
flutter pub get
flutter run
```

Add your Google Maps API key and configure the API base URL in the service layer before running.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer in Dhaka, Bangladesh. I build iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
