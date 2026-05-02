# 📱 SmartOrganizer — AI Photo Gallery Organizer

एक Android app जो आपकी gallery की photos को automatically AI की मदद से अलग-अलग folders में sort करती है।

---

## 🗂️ Auto-Created Folders

| Folder | Description |
|--------|-------------|
| 🪞 Almirah Design | अलमारी / Wardrobe photos |
| 🛋️ Sofa Design | Sofa / Couch photos |
| 🍳 Kitchen Design | Kitchen / Modular kitchen |
| 🛏️ Bed Design | Bed / Bedroom photos |
| 🏠 Living Room | Hall / Drawing room |
| 🛁 Bathroom Design | Bathroom / Washroom |
| 📂 Other | Unrecognized photos |

---

## 🚀 Setup Instructions

### Step 1 — Flutter Install करें
```bash
# Flutter SDK download करें:
https://flutter.dev/docs/get-started/install/windows

# Android Studio install करें + Android SDK setup करें
```

### Step 2 — Project Clone / Download करें
```bash
# इस folder को कहीं भी रखें, फिर:
cd smart_organizer
```

### Step 3 — Dependencies Install करें
```bash
flutter pub get
```

### Step 4 — App Run करें
```bash
# Phone को USB से connect करें (Developer Mode ON करें)
flutter run

# या APK बनाएं:
flutter build apk --release
# APK मिलेगी: build/app/outputs/flutter-apk/app-release.apk
```

---

## 📱 App Features

- ✅ **Gallery Access** — सभी photos & videos automatically load होती हैं
- ✅ **AI Classifier** — Google ML Kit से photos identify होती हैं
- ✅ **Smart Folders** — Almirah, Sofa, Kitchen, Bed, Living Room अलग-अलग
- ✅ **Videos Support** — Photos के साथ videos भी sort होती हैं
- ✅ **Progress Bar** — Analysis progress real-time दिखती है
- ✅ **Dark Theme** — Beautiful purple dark UI
- ✅ **4 Tabs** — Folders / All Photos / Videos / Recent

---

## 🔧 How AI Works

1. App आपकी gallery open करती है
2. हर photo को **Google ML Kit Image Labeler** को देती है
3. ML Kit photo में objects detect करता है (e.g., "sofa", "kitchen", "wardrobe")
4. Detected labels को folder keywords से match किया जाता है
5. Best match वाले folder में photo sort हो जाती है
6. Confidence score भी दिखाया जाता है

---

## 📦 Dependencies Used

```yaml
photo_manager: ^3.0.0       # Gallery access
google_ml_kit: ^0.18.0      # AI image classification  
permission_handler: ^11.0.0 # Storage permissions
path_provider: ^2.1.0       # File paths
```

---

## ⚠️ Permissions Required

- **READ_MEDIA_IMAGES** — Photos access (Android 13+)
- **READ_MEDIA_VIDEO** — Videos access (Android 13+)
- **READ_EXTERNAL_STORAGE** — Android 12 and below
- **INTERNET** — ML model download (first run only)

---

## 🛠️ Troubleshooting

**Photos नहीं दिख रहीं?**
→ Phone Settings → Apps → SmartOrganizer → Permissions → Storage = Allow All

**AI sort नहीं हो रही?**
→ Internet connection check करें (first time ML model download होती है ~20MB)

**Build error आ रहा है?**
```bash
flutter clean
flutter pub get
flutter run
```

---

## 📞 Support
अगर कोई problem हो तो Claude से पूछें! 😊
