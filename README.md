### Ghaith Al-Muslim | غيث المسلم

A cross-platform Flutter Islamic app that helps Muslims organize their daily worship, track adhkar, read Quran, and receive spiritual reminders. It features a clean UI, bilingual support (Arabic/English), offline-first storage, notifications, and responsive layouts for mobile, tablet, desktop, and web.

---

### Features

- **Daily adhkar management**: Morning & evening adhkar, after prayer adhkar, sleep & wake-up adhkar.
- **Quran reading**: Browse surahs and verses, save last read position, night reading mode.
- **Notifications & reminders**: Adhkar reminders and optional prayer notifications.
- **Offline-first storage**: Full access without internet using Hive local storage.
- **Localization (i18n)**: Arabic and English using JSON translations in `assets/i18n`.
- **Responsive UI**: Adaptive layouts for phone, tablet, desktop, and web.
- **Theming**: Light / dark mode and UI customization.
- **Performance optimized**: Smooth UI and low battery consumption.
- **User settings**: Language control, notification preferences, theme selection.
- **Cloud-ready (optional)**: Authentication & sync can be added later.

---

### Screenshots / Demo

Replace these with your real screenshots or GIFs:

![Home](assets/screenshots/home.jpg)  
![Settings](assets/screenshots/settings.jpg)
![Quran](assets/screenshots/quran.jpg)  
![Adhkar](assets/screenshots/adhkar.jpg)

---

### Folder Structure

- `lib/main.dart`: App entry point, localization setup, theming, and BLoC providers.
- `lib/core/`
  - `models/`: Core domain models.
  - `services/`: Notification service, settings service, data handlers.
  - `util/`: Colors, styles, localization helpers.
  - `widgets/`: Reusable shared widgets.
- `lib/features/`
  - `adhkar/`: Adhkar screens, cubits, models, widgets.
  - `quran/`: Quran reader screens and logic.
  - `notifications/`: Reminder scheduling and handlers.
  - `settings/`: App settings views and cubits.
  - `splash/`: Splash screen and animations.
- `assets/`
  - `images/`: PNG/SVG assets.
  - `i18n/`: `en.json`, `ar.json` localization files.
  - `fonts/`: Custom font files.
- Platform folders: `android/`, `ios/`, `web/`, `windows/`, `macos/`, `linux/`.

---

### Key Workflows

- **Adhkar Management**

  - Load adhkar from local storage.
  - Save daily progress (done / not done).
  - Reset progress automatically.

- **Notifications**

  - Scheduled using:
    - `flutter_local_notifications`
    - `timezone`

- **Settings Management**

  - Change language.
  - Enable / disable notifications.
  - Switch between dark / light mode.

- **Localization**
  - Using `AppLocalizations`
  - Translation files:
    ```
    assets/i18n/en.json
    assets/i18n/ar.json
    ```

---

### Dependencies

Core packages in use (see `pubspec.yaml` for full list):

- `flutter_bloc` / `bloc`: State management.
- `equatable`: State/model equality.
- `hive` / `hive_flutter`: Offline-first local storage.
- `flutter_local_notifications` + `timezone`: Notifications.
- `intl`: Localization utilities.
- `shared_preferences`: Settings storage.
- `flutter_svg`: SVG support.
- `lottie`: Animations.
- `url_launcher`: External links.
- `package_info_plus`: App info.

Dev tooling:

- `build_runner`
- `flutter_lints`

---

### Contributing

Contributions are welcome!

1. Fork the repo and create your feature branch:
   ```bash
   git checkout -b feature/my-feature
   ```
