# NetMonitor Pro — PORT35 FIXED

Android project for monitoring TCP/UDP endpoints from selected applications
using Android VpnService, without root.

Build target:
- compileSdk 35
- targetSdk 35
- minSdk 23
- Java 17
- Android Gradle Plugin 8.7.3
- Gradle 8.9

GitHub Actions:
1. Upload all files to one repository folder.
2. Make sure `build-apk.yml` is inside `.github/workflows/` if using GitHub's normal Actions discovery.
3. Run the workflow manually from Actions.

The application asks Android for VPN permission and only routes the
applications selected by the user through the VPN.
