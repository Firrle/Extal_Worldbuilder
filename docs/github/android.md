# Extal World Builder for Android

[Back to the main page](../../README.md)

<p align="center">
  <img src="android/tablet-draft.png" alt="Extal on an Android tablet held sideways" width="100%">
</p>

<p align="center">
  The five core tabs of Extal World Builder on Android phones and tablets: Draft, World, Characters, Timeline and Maps.
</p>

> **Early test version.** This is a proof of concept, built as a debug APK for testing. It opens the same vault files
> as the desktop app, but keep a copy of your vault while you try it.

## What it does

The Android version keeps the parts of Extal you write and plan with, and leaves the desktop extras behind.

- `Draft` for chapters and scenes, with the binder, page setup, scene recovery snapshots and word counts
- `World` for encyclopedia topics and their links
- `Characters` for profiles, biographies, notes and relationships
- `Timeline` for the order of events, with each event's own text
- `Maps` for markers, roads, regions and travel-time measurement

It opens a desktop vault as it is. Everything you change on the phone is saved back to the same file, so the vault
can move between the desktop and the phone.

## On a phone

The tabs sit along the bottom of the screen, within reach of your thumb. The editor gets the full width, and the two
side panels slide in over it when you need them:

- **☰** opens the list on the left: the Draft binder, the World topics, the characters, the events or the maps.
- **Details** opens the panel on the right, with everything for the selected item.
- **⋮** holds New Vault, Load Vault, Save As, Settings and About.

Tap beside a panel to close it. Android's Back button closes menus, dialogs and panels before it leaves the app.

### Draft

Write in the editor, pick chapters and scenes from the binder, and keep scene details, page setup and recovery
snapshots in the Details panel.

<p>
  <img src="android/draft-editor.png" alt="Draft editor" width="32%">
  <img src="android/draft-binder.png" alt="Draft binder" width="32%">
  <img src="android/draft-details.png" alt="Draft details panel" width="32%">
</p>

The keyboard only comes up when you tap into the text, and the line you are typing stays in view above it.
A long press selects text, with Android's own cut, copy and paste.

<p>
  <img src="android/draft-typing.png" alt="Typing in the Draft editor" width="32%">
</p>

### World

Browse topics in the list, read and edit them at full width, and manage their links in the Details panel.
Topic templates with several columns are stacked into one on a phone. Your vault keeps the columns.

<p>
  <img src="android/world-topic.png" alt="World topic" width="32%">
  <img src="android/world-list.png" alt="World topic list" width="32%">
  <img src="android/world-details.png" alt="World topic details" width="32%">
</p>

### Characters

Each character has an overview, a biography, notes and relationships.

<p>
  <img src="android/characters-overview.png" alt="Character overview" width="32%">
  <img src="android/characters-relationships.png" alt="Character relationships" width="32%">
  <img src="android/characters-list.png" alt="Character list" width="32%">
</p>

### Timeline

The timeline and an event's text each get the whole screen. Tap an event to open its text, and switch back with the
bar at the top.

<p>
  <img src="android/timeline.png" alt="Timeline" width="32%">
  <img src="android/timeline-event-text.png" alt="Event text" width="32%">
</p>

### Maps

Pan and zoom with your fingers, place markers, and measure travel time along a path. Roads, regions and
terrain from the desktop show as they are, and the travel time takes the terrain into account.

<p>
  <img src="android/maps.png" alt="Map with markers, a road and a region" width="32%">
  <img src="android/maps-measure.png" alt="Measuring travel time on a map" width="32%">
</p>

### Menu and Settings

<p>
  <img src="android/menu.png" alt="The menu" width="32%">
  <img src="android/settings.png" alt="Settings" width="32%">
</p>

## On a tablet

Held sideways, a tablet keeps the desktop layout, with the list, the editor and the Details panel side by side, as in
the picture at the top. Held upright, it uses the phone layout.

## What is left out

The Android version drops the desktop-only features: the AI tools, scanning files and folders, text to speech,
LanguageTool, the scene map and most of the search tools.

## Vault files

- **Load Vault** and **Save As** use Android's file picker, so a vault can live in internal storage, on an SD card
  or in a cloud folder that shows up in the picker. Autosave writes back to the file you picked, and the app reopens
  it next time.
- Large vaults work: a 40 MB vault full of draft snapshots opens and saves on a phone.
- The app keeps its own backups of each vault and saves when you leave it. A very large vault takes a second or two
  to save, so give it a moment before you swipe the app away.
- Pictures on the desktop are linked by their place on your computer, so they don't show on Android. Use
  **Replace Image** on a map, or add the picture again, and it is stored inside the vault file. A map keeps its
  exact size, so markers, roads and regions stay where they were.

## Install

Download the `.apk` from the latest [GitHub release](https://github.com/Firrle/Extal_Worldbuilder/releases), open it on your
Android device, and allow the install when Android asks. It needs Android 7 or later, with an up-to-date Android System WebView.
It is a debug build, so Android may warn that it comes from an unknown source.
