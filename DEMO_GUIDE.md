# Teresia — Demo guide

## Build Android

The current demo build starts on the map of verified nearby stores. The backend URL must be embedded at build time.

PowerShell:

```powershell
cd C:\Teresia\teresia-mobile
$env:EXPO_PUBLIC_API_BASE_URL = "https://teresia-backend.onrender.com"
$env:NODE_ENV = "production"

npm install
npx tsc --noEmit
npm run doctor
npx expo prebuild --platform android

cd android
.\gradlew assembleRelease

adb install -r .\app\build\outputs\apk\release\app-release.apk
```

If Android reports that the app is already installed, the `-r` option reinstalls the APK while retaining app data where Android permits it.

## Download APK built by GitHub Actions

The Mobile CI workflow now embeds the Validation backend URL and uploads the release APK as the artifact `teresia-android-release` (retention 14 days). Open the [Mobile CI run](https://github.com/robmir77/teresia-mobile/actions/runs/52290886906), wait for a successful conclusion, then download the artifact from the Artifacts section and extract `app-release.apk`.

## Demo flow

1. Open Teresia with an internet connection.
2. The app automatically requests nearby stores from the configured backend. Initial center: Milan (Piazza Duomo), radius: 5 km.
3. The current verified catalog should return four Carrefour Express stores in Milan. The map and list show the same stores.
4. Tap a store marker or list card to view its verified summary and any phone/website fields actually returned by the backend.
5. Change the radius and tap **Negozi** to refresh the catalog for the current map center. Use **La mia posizione** to move the search origin, then tap **Negozi** to refresh.
6. Try **Cerca prezzi** to verify the guarded empty/unavailable state. This is expected until at least one source has documented downstream rights and store-level price applicability.

## What this demo does and does not prove

- Map rendering uses MapLibre with OpenFreeMap; internet access is required.
- The four active stores are independently verified and have verified coordinates in the Validation database.
- Store details are loaded from the backend; unavailable optional details do not block the map.
- Distance currently means straight-line distance, not driving/walking route distance.
- No prices are fabricated or seeded. The live price endpoint remains fail-closed (HTTP 503) while source rights are pending.
- Esselunga, Lidl and ALDI remain disabled/PENDING in the source registry. ALDI H371 identifies Via Cenisio 11, but it is not yet a verified Teresia store record and the feed's store-price applicability is not yet proven.
- The map-first startup change passed Mobile CI run 52285218405. The Android native release build passed in run 52285909360. Run 52290886906 adds an APK artifact upload and embeds the Validation backend URL; wait for its success before downloading that APK. Run Expo prebuild before entering android because the native project is generated from app.config.ts and is not committed in the repository. A further CI update now adds Expo Android prebuild and Gradle assembleRelease (commit d4dd12745768ae32fc49a13eeacb4a37ad483cec; run 52285800196 queued). Backend CI run 52285187418 passed 63/63 tests, including the PostgreSQL rights integration test; Render deploy dep-dcp4eog2206s73bl72gg is LIVE with Flyway schema v6 up to date. Native Android assembly and device verification remain manual Testbook item DAT-042.

## Backend and database

- Render backend: https://teresia-backend.onrender.com
- Health endpoint: https://teresia-backend.onrender.com/q/health
- Nearby stores: `GET /api/v1/stores/nearby?lat=45.4642&lon=9.1900&radiusKm=5&limit=50`
- Offers map: `GET /api/v1/offers/map?query=latte&lat=45.4642&lon=9.1900&radiusKm=5&sort=price&limit=50` (expected unavailable until G1)

Do not enable a retailer source or create an APPROVED grant based only on a verbal confirmation. Archive and review the exact authorization scope first.


## Gestione errori catalogo

Se il backend non risponde o restituisce un errore HTTP, la schermata mostra ora il codice applicativo e il request ID quando disponibili, distinguendo l'errore di rete da un catalogo realmente vuoto. La correzione è nel commit mobile 4a1a31af67e15993a084183973e18efe50854430; CI in attesa.
