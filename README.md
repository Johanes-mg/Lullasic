<div align="center">
<img src="logo.png" alt="Lullasic Logo" width="120" />
<h1>Lullasic</h1>
<h3>Offline Android audio player built in Kotlin with real-time speed and pitch control, interactive waveform scrubbing, and built-in audio tools</h3>
<strong>100% offline, free, and closed-source Android music player built in Kotlin, designed to stay fast, smooth, and reliable from older phones to modern devices.</strong>
<br />
<br />
<img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=flat-square" alt="Kotlin" />
<img src="https://img.shields.io/badge/Platform-Android%206.0%2B-3DDC84?style=flat-square" alt="Platform" />
<img src="https://img.shields.io/badge/License-Closed%20Source-1F242E?style=flat-square" alt="License" />
</div>

---

## Introduction

Lullasic is built for listeners who keep personal audio collections on Android and want fast, reliable, distraction-free playback without accounts, advertisements, subscriptions, or internet access. It combines everyday local music playback with precision tools for tempo and pitch control, waveform navigation, A-B looping, queue management, and offline audio export. Tested across both older and modern Android devices, Lullasic delivers responsive performance while keeping every feature completely local.

## Overview

Lullasic scans local audio files stored on your device, organizes your collection across multiple browsing views, and plays music smoothly in the foreground or background. From the player screen, you can scrub directly across a scrolling waveform, adjust playback speed and musical pitch either linked or independently, loop specific passages with A-B markers, manage a live playback queue, edit track metadata, trim audio clips, and export modified tracks with your custom speed and pitch settings applied.

## Features

### Library Browsing and Smart Navigation

- Broad local format support covering MP3, FLAC, WAV, OGG, M4A, OPUS, and AAC audio files
- Six dedicated browsing tabs to explore your collection by Tracks, Folders, Artists, Albums, Genres, and Recently Added files
- Natural, accent-insensitive sorting inside folders so numbered files appear in human order (for example, Track 2 before Track 10)
- Instant real-time search across track titles, artists, albums, folder names, and file names, ignoring case and accents
- Manual library refresh at any time to pick up newly added or moved audio files
- Direct support for opening external audio files from file managers or other apps, with an immediate choice to Play now, Play next, or Add to the end of the queue
- Automatic album artwork loading with clean fallback icons when embedded art is unavailable

### Real-Time Speed and Pitch Control

- Continuous playback speed adjustment from 50% to 200% using a smooth slider or quick -5% and +5% step buttons
- One-tap link and unlink toggle between speed and pitch:
  - When linked, pitch shifts naturally with playback speed
  - When unlinked, a dedicated Pitch control panel smoothly expands so you can adjust tempo and pitch independently
- Independent pitch shifting from -24.0 to +12.0 semitones via slider or precise +/-0.5 semitone step buttons
- Dedicated instant reset buttons to return speed, pitch, or both to their default values (100% and 0.0 st)
- Automatic persistence of your speed, pitch, and link preferences across tracks and app restarts

### Interactive Waveform and Precision Scrubbing

- Centered real audio waveform generated directly from each track for accurate visual feedback
- Smooth horizontal scrolling synchronized with the current playback position, without vertical jitter
- Touch-and-drag scrubbing directly on the waveform to move backward or forward through the song with precision
- Clear visual distinction between played and upcoming sections of the track, centered on a fixed playback indicator

### A-B Loop for Practice and Study

- Set a start marker (A) and an end marker (B) at any point during playback to automatically repeat a specific section
- Color-coded A and B markers displayed directly on the scrolling waveform for immediate visual reference
- One-tap clear button (X) to disable the loop and resume normal playback

### Playback Controls and Smooth Transitions

- Full transport controls: Previous track, Rewind 5 seconds (-5s), Play/Pause, Fast-forward 5 seconds (+5s), and Next track
- Smart Previous behavior: restarts the current track if more than 3 seconds have elapsed, or jumps to the previous track otherwise
- Three repeat modes: Repeat Off, Repeat All, and Repeat One
- Instant Shuffle mode that reorganizes the queue on the fly without interrupting the currently playing track, and restores the original order when turned off
- Gapless playback support for seamless transitions between consecutive tracks
- Adjustable Crossfade from 0 to 12 seconds for smooth fade-in and fade-out transitions
- Automatic session memory that saves and restores your playback queue, current track, exact position, shuffle state, and repeat mode

### Playback Queue Management

- Dedicated queue screen displaying your current position in the list and the total number of queued tracks
- Drag-and-drop vertical reordering so you can change the upcoming track order without stopping playback
- Horizontal swipe-to-remove gesture to quickly drop tracks from the queue
- Per-track context menu with three actions:
  - Details: view artwork, title, artist, album, genre, folder, duration, and file location
  - Remove from queue: take the track out of the current playback list
  - Delete from device: permanently remove the audio file from device storage

### Built-In Audio Editing and Export Tools

- Tag Editor: edit and save local metadata overrides for Title, Artist, Album, and Genre
- Audio Trimmer: enter start and end times in seconds to extract a clean audio clip saved directly to your device's Music/Lullasic_Clips folder
- Modify and Export Music: render the current track with your active speed and pitch settings permanently applied, preserving track metadata, and save the resulting audio file to your device's Music/Lullasic folder

### Background Playback and Quick Controls

- Reliable background playback that continues seamlessly when the screen is turned off or while using other apps
- Automatic pause when headphones or audio output devices are disconnected
- Dedicated media notification with album artwork and five ordered controls: Previous, -5s, Play/Pause, +5s, and Next (compact view displays Previous, Play/Pause, and Next)
- Persistent mini-player bar at the bottom of the library screen displaying the active track artwork, title, artist, album, and all five playback controls

### Personalization and Bilingual Experience

- Full Dark theme and Light theme support with high-contrast colors for comfortable day and night listening
- Complete bilingual interface available in French (FR) and English (EN), switchable at any time in Settings

## User Interface

Lullasic features a clean, focused layout designed for effortless one-handed use and clear readability. High-contrast icons, marquee scrolling for long track titles, smooth animated panels, and adaptive system bar spacing ensure a consistent experience across different screen sizes and orientations.

## Technology

- Built in **Kotlin** for Android.

## Data Storage and Privacy

- Operates 100% offline with zero accounts, zero advertisements, and zero telemetry
- All preferences, session state, metadata edits, and speed/pitch settings remain strictly on your device
- Exported audio clips and speed/pitch-modified tracks are saved locally inside your device's Music directory
- No data is ever transmitted to external servers

## Permissions

Lullasic requests only the permissions strictly required for local audio playback and file export:

- Audio storage read access: required to scan and play local audio files stored on your device
- Legacy storage write access (Android 10 and earlier): required to save trimmed clips and exported tracks in the Music folder
- Notifications (Android 13 and newer): required to display the active media playback controls in the notification shade
- Foreground media playback and wake lock: required to keep music playing reliably in the background and when the screen is off
- No internet permission is requested

## Roadmap

- [ ] User-created custom playlists alongside folder and tag browsing
- [ ] Additional export format options for modified tracks and clips
- [ ] Extended playback and library customization options

## Author

**Johanes-mg**

## License

Closed Source. All rights reserved.

This software is proprietary. Unauthorized copying, redistribution, decompilation, reverse engineering, or modification of this application without explicit permission from the author is prohibited.

<div align="center">
<strong>Fast, offline, and free local audio playback built in Kotlin for everyday Android devices.</strong>
<br />
<em>Lullasic audio player engineered for smooth control from older phones to modern screens.</em>
</div>