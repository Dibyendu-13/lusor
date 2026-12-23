---
name: android-files
description: Find a known local file in Downloads using the built-in Android Files app. Use when the task involves locating a download by name or opening a local PDF.
keywords: [android files, documentsui, downloads, local storage, pdf]
platform: android
app_package: com.google.android.documentsui
author: Dibyendu-13
---

## Find a file in Downloads

- Open Files and read the current screen. The app can already be in Downloads. Look for the **Downloads** title and **Files in Downloads** heading.
- To change locations, tap the toolbar button with accessibility description **Show roots**. In a Lusor direct turn use `{"type":"tap","desc":"Show roots"}`, or use its ref and sequence from a fresh snapshot. The button has an accessibility description rather than a text label.
- In the drawer, choose **Downloads**. Match the full filename in the file list. If the Downloads shortcut cannot load its contents or does not show the requested file, open **Show roots** again, choose the device's internal storage entry, and open the **Download** folder. The storage entry can be named after the device. Wait for its folder list to show **Download** before tapping it. If a tap by name misses immediately after switching locations, read the new screen and target a fresh match.
- After opening the internal **Download** folder, check the **Files in Download** heading and confirm the exact filename appears. If the file is absent from both locations, report the filename and where you looked.

## Open a PDF

- Tap the exact PDF filename. Files may hand off to a separate viewer. If the first UI tree read after the tap fails, let the viewer load and request a fresh state before retrying the tap.
- Confirm that the viewer shows the requested filename and a document page. If the system asks which app to use, use the viewer the user requested or ask which to use.
- If the task calls for returning to Files, go back from the viewer and confirm the folder listing is visible again.
