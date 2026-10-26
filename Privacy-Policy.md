# W-GPSTest Privacy Policy

Last updated: October 26, 2026

## 1. Scope and developer

This policy applies to the Google Maps edition of **W-GPSTest**, package name **com.baiwolf.wgpstest**, maintained by **BaiWolf**. W-GPSTest is an open-source Android tool for viewing GNSS satellite signals, location, motion, and receiver capabilities. It is based on GPSTest but is maintained independently; the upstream authors do not operate or endorse W-GPSTest.

The app does not require an account and does not include advertising or a separate advertising or analytics SDK. Ordinary GNSS readings are processed on your device. The developer does not operate a backend that automatically receives your location or GNSS logs. Network services and optional submissions described below have their own data handling.

## 2. Location, GNSS, and sensor information

With your permission, the app accesses precise or approximate location, coordinates, altitude, speed, course, accuracy, satellite signals, and available GNSS measurements and navigation messages. Available device sensors may supply orientation or other measurements. The app uses this information to show its screens, calculate statistics and accuracy, and produce logs when you enable logging.

An active positioning session may continue through the app's foreground location service while another app is visible, subject to Android permissions and notification settings. You can stop positioning in the app or revoke location permission in Android Settings. Some features will then be unavailable.

## 3. Local storage, logs, and sharing

Preferences, receiver capability information, and session data may be kept locally. If you enable file logging, CSV or JSON files can contain sensitive information, including precise locations, timestamps, GNSS readings, sensor measurements, and device details. Diagnostic output may also be written to Android's system log according to your logging settings.

Log files are stored as ordinary files, not encrypted by W-GPSTest. Protect your device and review files before sharing them. The Share features send only the content you choose to the app or recipient you select. The recipient's privacy practices then apply. Copies exported or shared outside W-GPSTest are outside the developer's control.

## 4. Google Maps and Google Play services

The Google edition uses Google Maps SDK for Android and Google Play services to display maps and location-related content. Showing maps requires communication with Google. Google may process map requests and viewed areas, IP addresses, device and SDK information, identifiers, usage or interaction information, and diagnostics, depending on the SDK version, service, configuration, and your use.

Google handles this information under its own terms and privacy policy. W-GPSTest does not control Google's retention or deletion practices. You can use the app's GNSS screens without opening map-based screens, although some other optional features also use network services as described below.

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Google Maps Platform Terms](https://cloud.google.com/maps-platform/terms)
- [Maps SDK data disclosure information](https://developers.google.com/maps/documentation/android-sdk/play-data-disclosure) (describes Google's current SDK; collection can differ between versions)

## 5. Optional device-capability submission and geocoding

The Share dialog retains a Device page for contributing to the upstream **GPSTest Database**, a crowdsourced resource operated separately from W-GPSTest. Opening that page can invoke Android's geocoding service to determine your country from your current coordinates, before you press Upload. Depending on the device's geocoding provider, the lookup may send coordinates to that provider over the network.

Pressing Upload sends device and GNSS capability information to the upstream database through a Google-hosted Apps Script endpoint. Fields include manufacturer, model and device name, Android version and build information, app version, GNSS hardware information, supported constellations and frequencies, receiver and antenna capabilities, and the country derived by the lookup. The submission fields do not include your precise latitude and longitude, but the service receives network request information such as your IP address. Submitted capability information is intended to contribute to a public device database.

Opening the Device page does not itself submit the capability report. You can avoid the country lookup by not opening this page and avoid submitting the report by not pressing Upload. Core positioning functions do not require a submission. The database operator and service providers control any server records and retention; the W-GPSTest developer cannot promise to delete records from their systems.

- [Upstream GPSTest project and database information](https://github.com/barbeau/gpstest)
- [Upstream privacy policy](https://github.com/barbeau/gpstest/wiki/Privacy-Policy)

## 6. GNSS assistance and other network services

If you choose Inject Time or Inject PSDS/assistance-data commands, Android may contact time or satellite-assistance servers provided by the device manufacturer or its partners. These services may receive IP addresses and request or device information. Their operation depends on the device and is governed by the relevant provider's practices. Following external links opens third-party websites whose privacy policies apply.

## 7. Retention, deletion, and your choices

Local preferences and app-owned files remain until you remove or reset them or Android removes them. You can stop logging, delete log files, revoke permissions, clear the app's storage, or uninstall it. Files you exported, backups, Android system logs, and copies held by recipients may remain and must be managed separately.

W-GPSTest has no user accounts to delete. The developer does not maintain a central store of ordinary location sessions or GNSS logs. Google and other external services retain and delete information under their own policies. For information you choose to send directly to the developer, request removal through the contact mechanism below; public issue history or third-party copies may require action by the relevant platform operator.

Network features use HTTPS where the endpoint is configured by the app, while device-managed assistance and geocoding services are controlled by their providers. No storage or transmission method can be guaranteed completely secure.

## 8. Contact and policy changes

For privacy questions or requests, contact **BaiWolf** through the [W-GPSTest issue tracker](https://github.com/BaiWolf/W-GPSTest/issues). Issues are public: do not post precise locations, private logs, passwords, API keys, or other confidential information. You can first request a suitable way to communicate privately without publishing that information.

Changes to this policy will be published on this page with an updated date. This page describes W-GPSTest's implementation independently; it is informed by the upstream policy and the app's source code, rather than a verbatim copy of the upstream text.
