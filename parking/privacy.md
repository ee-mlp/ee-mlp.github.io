# Parking Nearby — Privacy Policy

*Last updated: December 2, 2026 · Bundle ID: `ee.mlp.parkimine`*

## 1. Overview
**Parking Nearby** helps you locate parking lots and municipal parking zones in Estonia on iPhone and Apple CarPlay. We built the app so it works without accounts, advertising, or user tracking.

## 2. Data Collection
**We do not collect, store, sell, or share personal data.**

- No user accounts or sign-in are required.
- No third-party analytics, crash-reporting, or advertising SDKs are included.
- No tracking across apps or websites is performed.

## 3. Location Services
If you grant permission (*While Using the App*), Parking Nearby uses Apple `CoreLocation` strictly on your device to center the map and calculate distances to nearby parking lots and zones. Your location coordinates are never transmitted to our servers or third parties. You can revoke location permission at any time in iOS **Settings → Privacy & Security → Location Services**, or use address search without granting location access.

## 4. Public Parking Data & Local Caching
The app downloads public parking lot and tariff metadata via a standard HTTPS request to `https://mlp.ee/parking/parking.json`. No user identifiers, location coordinates, or search queries are sent in that request. A copy of this public dataset is cached locally inside the app's iOS container cache so the app stays responsive and can check cache freshness.

## 5. Apple MapKit & Apple Maps
Map tiles, address search suggestions, and turn-by-turn navigation handoff are powered by Apple's built-in MapKit and Apple Maps services. Requests handled by Apple MapKit/Maps are governed by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## 6. Changes to This Policy
If our data practices change in a future release, we will update this page and its "Last updated" date before publishing the update.

---

## Support
Need help with Parking Nearby, found outdated parking tariff information, or have a privacy question?

- **Email:** martin@mlp.ee
- **Website:** https://mlp.ee/parking/

**Quick troubleshooting:** Pull down on the parking list to refresh parking data, or ensure Location Services are enabled if you want the map to automatically center on your current position.
