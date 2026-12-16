# My Daily Planner — Haseen Khan

A colorful Android Studio starter project using Kotlin + Jetpack Compose.

## Included
- Opening greeting: **بِسْمِ اللّٰهِ الرَّحْمٰنِ الرَّحِيْمِ**
- Personalized welcome: **خوش آمدید، حسین خان**
- Urdu / English toggle
- Colorful dashboard and progress indicator
- Add, complete, and delete daily tasks
- Local task persistence
- Exact-time reminder scheduling and notification channel

## Build the APK
1. Install Android Studio (latest stable) on a computer.
2. Open this folder as an existing project.
3. Allow Gradle sync to finish.
4. Connect an Android phone or use an emulator and press Run.
5. To create an APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

The APK is not precompiled in this package. Build it with Android Studio. On Android 13+, allow notifications. On Android 12+, allow exact alarms in system settings if the device requests it. Android battery restrictions can still affect reminder delivery.

## Important limitations of this starter
- Reminders are scheduled for the next occurrence when a task is added; editing/deleting a task does not yet reschedule/cancel its pending alarm.
- Daily repeat scheduling, boot rescheduling, full calendar history, and multilingual task labels are planned enhancements.
- Test reminders on your phone before relying on them.
