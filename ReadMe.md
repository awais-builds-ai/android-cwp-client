# Android CWP Client

Android CWP Client turns your phone into a signaling key. Press and hold the on-screen lamp to send a signal, then release it to stop. Other clients on the same CWP server and channel can follow the timing of your taps through flashes and optional beeps.

## Send your first signal

1. Open **CWP Server** in settings and enter the address and port of a compatible server. The server runs separately from this app.
2. Swipe right to the controls and tap **Connect**.
3. Choose the same frequency as the person you're signaling. The default is **1**. To switch channels while connected, enter a frequency and tap **Change**.
4. Swipe left to the lamp. Try three short taps followed by one long press.

The lamp is off when disconnected, dim when the line is idle (**Line Down**), and bright during a signal (**Line Up**). The left indicator shows when you're pressing the lamp. The right indicator shows a signal from the server.

Under **Beep**, you can mute the tone or adjust its volume. Under **CWP Server**, you can turn automatic reconnection on or off.

## Screenshots

| Connection controls | Idle channel | Active signal |
| --- | --- | --- |
| ![Server and frequency controls](screenshots/initial/control_interface.png) | ![Dim lamp between signals](screenshots/connected/lineDownState.png) | ![Bright lamp during a signal](screenshots/connected/lineUpState.png) |

## Build and run

Open the repository root in Android Studio, install Android SDK Platform 28, and sync the project with the included Gradle wrapper. Run the **app** configuration on an emulator or device with Android 4.4 (API 19) or later.

The Java project targets API 28 and uses the legacy Fabric and Firebase Crashlytics plugins. Recent Android Studio versions may require updates to the build configuration.

## Credits

The app icon is by [photo3idea-studio](https://www.flaticon.com/authors/photo3idea-studio), the server icon by [Smashicons](https://www.flaticon.com/authors/smashicons), and the frequency and beep icons by [Freepik](https://www.freepik.com/), all via [Flaticon](https://www.flaticon.com/).

Copyright © 2019–2020 Awais Aslam.
