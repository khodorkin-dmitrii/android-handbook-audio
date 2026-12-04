# Android Handbook Audio 🎧

Android Handbook Audio is a native Android companion app for [Android Dev Handbook](https://khodorkin-dmitrii.github.io/android-dev-handbook/en/). It is designed to stream educational audio playlists published through the Handbook's GitHub Pages manifests.

The first content source is **Short Audio Notes**: concise topics covering Android, Kotlin, Computer Science, Coroutines, Architecture, Networking, Testing, and related areas in English and Russian.

<table>
  <tr>
    <td valign="top" width="40%">
      <h2>✨ Goals</h2>
      <ul>
        <li>Browse remote playlists and tracks.</li>
        <li>Stream audio directly from the Handbook.</li>
        <li>Support English and Russian content.</li>
        <li>Provide background playback and media controls.</li>
        <li>Provide synchronized transcripts with active cue highlighting and tap-to-seek.</li>
      </ul>
      <h2>🛠 Tech stack</h2>
      <ul>
        <li>Kotlin</li>
        <li>Jetpack Compose + Material 3</li>
        <li>AndroidX Navigation 3</li>
        <li>MVVM + StateFlow</li>
        <li>Hilt</li>
        <li>Retrofit / OkHttp / Kotlin Serialization</li>
        <li>AndroidX Media3</li>
        <li>DataStore</li>
      </ul>
    </td>
    <td valign="top" width="60%">
      <h2>📱 Player</h2>
      <img src="./screenshots/player-light-dark.png" alt="Full player with synchronized transcript in light and dark themes" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h2>🎬 App demo</h2>
      <a href="https://youtu.be/j8Brj8qWw1o">
        <img src="./screenshots/audioDemo.gif" alt="Android Handbook Audio app demo" width="500">
      </a>
      <p><a href="https://youtu.be/j8Brj8qWw1o"><strong>▶ Watch the full demo on YouTube</strong></a></p>
    </td>
  </tr>
</table>

## 🌐 Data source

Android Dev Handbook GitHub Pages acts as the app's static backend. The public catalog is available at:

https://khodorkin-dmitrii.github.io/android-dev-handbook/assets/audio/catalog.json

## 🗺 Roadmap

- [x] Project foundation
- [x] Remote catalog and playlist loading
- [x] Playlist screen
- [x] Track list
- [x] Streaming playback
- [x] Full player screen
- [x] Background playback / MediaSession
- [x] Playback polish and persistence
- [x] Language switching and preferred language
- [x] Cue-aligned position transfer between language renditions
- [x] Timed synchronized SRT transcripts
- [x] Inline SRT formatting (`italic`, `bold`, `underline`)
- [x] UI/UX polish: visual hierarchy, icon-based controls, spacing, and interaction feedback
- [ ] UI/UX accessibility and adaptive layouts for different screen sizes
- [ ] Static transcripts
- [ ] Content improvements: expand playlists, review translations, audio quality, and transcript parity
- [ ] Offline/caching experiments

## 🎧 How audio streaming works

The app uses Android Dev Handbook GitHub Pages as a static content backend. Metadata loading and audio streaming follow separate paths:

```text
GitHub Pages: catalog.json → playlist manifest → tracks and language-specific MP3 URLs
                                                     ↓
Compose UI → ViewModel → PlaybackController → MediaController
                                                     ↓
                                     PlaybackService / MediaSession
                                                     ↓
                                          ExoPlayer → HTTPS MP3
```

### From manifests to the playback queue

`RemoteCatalogRepository` loads `catalog.json` through Retrofit, OkHttp, and Kotlin Serialization. When a playlist is opened, the repository resolves its manifest URL from the catalog and loads the ordered track metadata. DTO mappers produce domain models, omit invalid track/rendition entries, and sort tracks by their manifest `order`.

Each track has a stable ID, such as `shorts.kotlin`, and separate language renditions containing audio and transcript URLs. To build the playback queue, the app selects the preferred language for each track, falling back to English and then to the first available rendition. Each queue entry becomes a Media3 `MediaItem`: `mediaId` holds the stable track ID, `uri` points to the audio file, and metadata carries the title, language, playlist, and transcript references.

### Streaming, buffering, and seeking

`Media3PlaybackController` sends the queue and selected track index to a `MediaController`, then calls `prepare()` and `play()`. The actual player is an `ExoPlayer` owned by `PlaybackService`, a `MediaSessionService`.

ExoPlayer streams the remote MP3 progressively over HTTPS, buffering media as it arrives so playback can begin before the entire file is downloaded. It handles loading, decoding, playback timing, seeking, and automatic transitions through the queue. Play/pause, previous/next, seek, and speed commands reach the player through the media session.

Retrofit/OkHttp is used for manifests, and OkHttp also fetches SRT transcripts. Audio uses ExoPlayer's default media-loading stack; the app does not inject the metadata OkHttp client into the player. No persistent audio cache or offline download layer is currently configured, so uncached audio requires network access.

### Background playback and UI state

The service owns both ExoPlayer and `MediaSession`, keeping playback independent of Activities, ViewModels, and Compose screens. Media3 provides background playback notification and system media controls through the session. The player is configured to handle audio focus and pause when audio becomes noisy, such as when headphones are disconnected.

The singleton `Media3PlaybackController` implements the app's `PlaybackController` boundary. It converts Media3 events into a `StateFlow<PlaybackState>` and refreshes position every 500 ms. ViewModels transform this into UI state containing the current track, playing/buffering status, position, duration, buffered position, speed, and errors. A playback failure is exposed to the UI; the retry action prepares the player again and requests playback.

### Position persistence, languages, and transcripts

DataStore saves a playback bookmark containing the track, language, audio URL, position, speed, and related metadata. Checkpoints occur on pause, track transitions, speed changes, and periodically during playback after the position has moved by at least 15 seconds since the previous checkpoint. On a fresh controller connection, the bookmark is prepared at the saved position without automatically starting playback. The playlist queue is rebuilt when its track metadata becomes available.

Timed SRT transcripts are loaded separately from audio. The player ViewModel derives the active cue from playback position, and tapping a cue sends a seek command through `PlaybackController`. When switching languages, the app keeps the logical track ID, playback speed, and play/pause intent while replacing the queue's rendition URLs. If both transcripts are available and have equal cue counts, it seeks to the corresponding cue's start in the target language; otherwise, it starts that rendition at zero.

## 🔗 Related

- [Android Dev Handbook](https://khodorkin-dmitrii.github.io/android-dev-handbook/en/)
