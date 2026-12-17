# Cash Calculator (PLN)

A simple cash-only register for Polish złoty, as an Android app.

- **Items:** type a price on the keypad and tap **Add** (`12,50 × 3` for three). Tap an item or "Whole sale", type a number and tap **%** for a discount.
- **Received:** tap the notes and coins the customer gives you, or type `250` or `100×4` and tap **OK**.
- **Change:** shows which notes and coins to hand back. Adjust it if you're out of a note.
- **Settings (gear):** dark/light theme, hide 1/2/5 gr coins (change rounds up to 10 gr), today's total, vibrate on tap, language (PL/EN; starts in the phone's language).

Works fully offline. Today's total is stored on the phone only.

## Install on your phone

Download the latest APK on the phone and open it:
**https://github.com/Kaktur/cash_calculator/releases/latest/download/CashCalculator.apk**

Android will ask you to allow installing apps from your browser or files app the first time.

## How it's built

Every push runs the GitHub Actions workflow in `.github/workflows/android.yml`, which builds the APK. Pushes to `main` also publish it as a new release; other branches keep it as a build artifact.

- App page: `app/src/main/assets/index.html` (the whole calculator, HTML/CSS/JS)
- Android shell: `app/src/main/java/pl/kaktur/cashcalculator/MainActivity.java` (full-screen WebView, vibration, status bar colour)

The APK is signed with `app/cashcalc.keystore` (password `android`), kept in the repo so every new version installs over the old one. Because it's public, it's only suitable for installing the app yourself, not for Google Play.

Fonts: Red Hat Display and Red Hat Text, SIL Open Font License (`app/src/main/assets/fonts/OFL-LICENSE.txt`).
