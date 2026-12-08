## 1.2.1

* **Fix:** Added Web compatibility in pubspec.yaml file to display in platform section.

---

## 1.2.0

* **New Feature (Flutter Web Updates):** Added out-of-the-box web application update checks in updateViaCustomApi using compile-time version detection (FLUTTER_BUILD_NAME with PackageInfo fallback).
* **Cache-Busting Reloads:** Added WebUpdater.reloadBrowser() powered by package:web and dart:js_interop, automatically unregistering stale service workers before reloading the browser tab.
* **Version Parsing Improvements:** Safely handles semantic version strings with build numbers (e.g., 0.0.2+1) and pre-release metadata during comparison.
* **Compatibility & Architecture:** Maintained 100% backward compatibility with existing updateNative and updateViaCustomApi signatures via conditional dart.library.js_interop stubs.

---

## 1.1.1

* **Note:** Requires a newer Flutter SDK (**Flutter 3.47+**) due to `package:material_ui` adoption. Developers on older Flutter versions should evaluate SDK compatibility before upgrading.
* **Fix:** Resolved build and import issues while preserving backward compatibility.

---

## 1.1.0

* **New Feature:** Added enterprise direct-download and silent/manual APK installation support via `EnterpriseInstaller`.
* **Flexible UI Options:** Built-in default download progress dialog supporting `forcedUpdate` and `bypassInDebug`, with a fully customisable `progressBuilder` hook.
* **Lightweight Networking:** Integrated stream-based binary downloading using the `http` package for optimal performance.
* **Security & Architecture:** Added native `FileProvider` and `Intent.ACTION_VIEW` integration via a dedicated MethodChannel pipeline.

---

## 1.0.0

* Initial release supporting native Android/iOS and custom server-driven update flows.
