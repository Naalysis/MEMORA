# MEMORA

Self-hosted personal cloud platform built around a shared Kotlin/Ktor core (`:core`), an Android 14 host app (`:android-app`) for the storage device (Samsung Galaxy A23), a desktop/Linux JVM server runner (`:server-jvm`), and a responsive React + Vite + Tailwind web client (`web/`).

## Project Structure

- [core](file:///c:/Users/Lenovo/OneDrive/Desktop/MEMORA/core/build.gradle.kts) — Shared Ktor API routes (`/api/v1/*`), HTTP `Range` streaming, MIME safety policy, auth/session logic, and platform interfaces (`StorageBackend`, `MetadataStore`, `SecretHasher`, `WebAssetProvider`).
- [android-app](file:///c:/Users/Lenovo/OneDrive/Desktop/MEMORA/android-app/build.gradle.kts) — Native Android 14 app (`Ktor CIO` + `SQLiteOpenHelper` + `argon2kt` + **SAF** `DocumentFile`/`ParcelFileDescriptor` + Foreground Service + Jetpack Compose host UI).
- [server-jvm](file:///c:/Users/Lenovo/OneDrive/Desktop/MEMORA/server-jvm/build.gradle.kts) — Portable JVM runner (`Netty` + `sqlite-jdbc` + `argon2-jvm` + `java.nio.file.Path`) and automated API test suite.
- [web](file:///c:/Users/Lenovo/OneDrive/Desktop/MEMORA/web/package.json) — Responsive React + Vite + Tailwind CSS + Lucide web client (dashboard, file manager, chunked uploads, photos/albums, read-only PDF/DOCX/XLSX/media previews).

---

## Build & Run

### 1. Build the Web Client & Bundle into Android Assets
Requires **Node.js 20+**:
```powershell
cd c:\Users\Lenovo\OneDrive\Desktop\MEMORA\web
npm install
npm run build:android
```
This outputs the built SPA into `android-app/src/main/assets/web/` so the Android Ktor server serves the web UI and `/api/v1/*` from the same origin.

### 2. Build & Install the Android Host App (Galaxy A23)
Requires **JDK 17+**, **Android SDK (API 34/35)**, and **Gradle 8.9+** (or Android Studio):
```powershell
cd c:\Users\Lenovo\OneDrive\Desktop\MEMORA
gradle :android-app:installDebug
```
On the Galaxy A23:
1. Open **Memora Host** and set your initial owner password (12+ characters).
2. Tap **Choose Folder** for **INTERNAL** and **SDCARD** to grant persistent SAF folder access.
3. Tap **Allow Unrestricted Battery Usage** so Android 14 / One UI does not suspend the foreground service.
4. Ensure **Tailscale** is connected, then tap **Start Server**.
5. From Chrome on your primary phone or laptop (connected to the same Tailscale tailnet), open the Tailscale URL shown in the app (e.g. `http://100.x.y.z:8080`).

### 3. Run Desktop JVM Tests & Local Dev Server
```powershell
cd c:\Users\Lenovo\OneDrive\Desktop\MEMORA
gradle :server-jvm:test
```

For fast local web + backend development on your PC:
```powershell
New-Item -ItemType Directory -Force -Path ".\test-storage\internal", ".\test-storage\sdcard" | Out-Null
$env:MEMORA_VOLUMES = "internal=$PWD\test-storage\internal,sdcard=$PWD\test-storage\sdcard"
$env:MEMORA_INITIAL_PASSWORD = "correct-horse-battery"
$env:MEMORA_COOKIE_SECURE = "false"
gradle :server-jvm:run
```
Then in `web/`, run `npm run dev` (proxied to `http://127.0.0.1:8080`).
