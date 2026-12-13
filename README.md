# Car Guard

Turns an Android phone into a car surveillance camera. It runs in Chrome, with detection done on the phone.

**Live app:** https://janarthanansekar.github.io/car-guard/

## Features

- Draw a box on the ground around the car
- Counts Person, Car, Bike and Animal entering the box
- Photo and video capture, with Record, Stop, Pause and Resume
- Siren and flash alerts, each with ON / OFF
- Zoom up to 4x and Auto / Day / Night brightness
- Black screen mode and battery saver
- Day-wise, month-wise and hour-wise reports, with Excel download
- Telegram photo alerts
- Box and settings remembered after reload
- Date and time as `dd:mm:yyyy hh:mm:ss AM/PM`

## How to use

1. Open the live app in Chrome and tap **Start camera**.
2. Allow camera access.
3. Drag a box on the ground around the car.
4. Keep the phone plugged in, unlocked and Chrome open.

## Telegram alerts

1. In Telegram, message **@BotFather**, send `/newbot` and copy the token.
2. Open your bot, tap **Start** and send `hi`.
3. Open `https://api.telegram.org/bot<TOKEN>/getUpdates` and note the `chat` `id`.
4. Enter the token and Chat ID in the app, tap **Test message**, then turn Telegram **ON**.

**Never commit your bot token to this repository.** The app stores it only in your phone's browser.

## Data and storage

- Records are kept in the phone's browser. Clearing site data erases them.
- Photos and videos inside the app are removed after 30 days; counts are kept.
- Files saved to Downloads must be cleared manually.
- With Telegram ON, alert photos are sent through Telegram.

## Limitations

- Detection can miss or miscount objects, especially at night or when they overlap.
- Flash control depends on the phone and browser.
- Excel links to photos and videos work on a computer when the files are in the same folder.
- Internet is needed to load the detection model and send Telegram alerts.

## Built with

HTML, JavaScript, TensorFlow.js (COCO-SSD) and SheetJS.

## Privacy

Point the camera at your own property as far as possible, and follow local rules on recording people.
