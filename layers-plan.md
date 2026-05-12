# Layers — App Build Plan (VS Code)

## Overview
Two phases: polished clickable mockup now, real Android AR app later.
Built in VS Code using React Native Expo — works on Android, previews on your phone instantly, one codebase for both phases.

---

## Why React Native + VS Code

- VS Code is the primary editor, no Android Studio needed for mockup phase
- Expo lets you preview on your phone instantly via QR code
- Same codebase becomes the real app in Phase 2
- You already know JS patterns from your coursework
- Expo Go app on your phone = live preview, no build step

---

## Phase 1 — Clickable Mockup

### Setup (one time)

```bash
npm install -g expo-cli
npx create-expo-app layers
cd layers
npm install @react-navigation/native @react-navigation/stack
npx expo install react-native-screens react-native-safe-area-context
npx expo start
# scan QR with Expo Go on your phone
```

### Folder structure

```
layers/
  assets/
    wesley_church.jpg         your photo of the building
    wesley_sepia.jpg          same photo, sepia filtered
  src/
    screens/
      SplashScreen.js
      ARCameraScreen.js
      HistoryScreen.js
      EcologyScreen.js
      BookmarkScreen.js
    components/
      ARCorners.js            four bracket corner overlays
      LayerTabBar.js          history / ecology / infra tabs
      BuildingPill.js         floating building name tag
      BookmarkButton.js       floating green bookmark button
      InfoCard.js             bottom info panel
      TimeSlider.js           year drag slider
    navigation/
      AppNavigator.js         stack navigator connecting all screens
    data/
      wesleyChurch.js         hardcoded building data
  App.js
```

### Screens to build

| Screen | Key elements | Navigates to |
|---|---|---|
| SplashScreen | Logo, tagline, open camera button | ARCameraScreen |
| ARCameraScreen | Photo bg, AR corner brackets, building pill, layer tabs, bookmark float | HistoryScreen, EcologyScreen, BookmarkScreen |
| HistoryScreen | Sepia photo bg, time slider, info card | EcologyScreen, BookmarkScreen |
| EcologyScreen | Photo bg + green overlay, species tag, info card | HistoryScreen, BookmarkScreen |
| BookmarkScreen | White card, photo header, facts, contested history tag, share button | SplashScreen |

### Hardcoded data (wesleyChurch.js)

```js
export const wesleyChurch = {
  name: "Wesley United Methodist Church",
  built: 1924,
  address: "Green Street, Champaign IL",
  historyFact: "Designed in collegiate gothic style. The spire was added in 1931 after a congregation fundraising campaign. Limestone quarried from southern Indiana.",
  ecologyFact: "Bur Oak (Quercus macrocarpa) — native to Illinois, estimated 80+ years old. Dominant species in Champaign County's original savanna ecosystem.",
  contested: "This site was a gathering point during the 1960s civil rights movement. Two perspectives on its history are available.",
  sliderRange: [1900, 2025],
}
```

### Build order

1. Get Expo running on your phone (just the blank app)
2. Build AppNavigator with all 5 screens stubbed (title only)
3. SplashScreen with working button
4. ARCameraScreen with photo background, AR corners, layer tabs
5. HistoryScreen with time slider
6. EcologyScreen with green tint overlay
7. BookmarkScreen
8. Polish: colors, fonts, transitions
9. Swap in your actual Wesley Church photo

---

## Phase 2 — Real App (later)

### What changes from Phase 1

| Feature | Phase 1 | Phase 2 |
|---|---|---|
| Camera | Static photo | Real camera via expo-camera |
| Building detection | Hardcoded | GPS + compass + location lookup |
| Layer content | Local JS file | API or SQLite database |
| Bookmarks | UI only | AsyncStorage or SQLite |

### Additional packages for Phase 2

```bash
npx expo install expo-camera
npx expo install expo-location
npx expo install @react-native-async-storage/async-storage
```

### Free data sources to use later

- **OpenStreetMap Overpass API** — building footprints and metadata
- **iNaturalist API** — plant and species data by GPS location
- **UIUC library digital archives** — Champaign historical photos
- **Wikipedia API** — building history as fallback

---

## VS Code extensions to install

- React Native Tools (Microsoft)
- ES7 React/Redux Snippets (dsznajder)
- Prettier (formatter)
- GitLens (you already use Git)

---

## Demo strategy

When presenting:
1. Run `npx expo start` in VS Code terminal
2. Open Expo Go on your phone
3. Scan the QR code
4. Hand the phone to the person — they tap through the full flow on a real device

No APK needed. No build step. Works immediately.
