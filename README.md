# Crossfade Animation in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/CrossFadeAnimation?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

An image viewer that crossfades between pictures, with a slider for the duration.

<img src="docs/preview.webp" width="280" alt="Images crossfading as the next button is tapped">

## How it works

- `Crossfade` switches between images when the index changes.
- The arrow buttons use `tween`, and the random button uses `keyframes`.
- The slider sets the duration between 300 and 2000 ms.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/crossfadeanimation/MainActivity.kt).

## License

[MIT](LICENSE)
