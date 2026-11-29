---
name: do-not-disturb
description: Use when testing, verifying, automating or capturing screenshots of a running GUI or web app, or running code that plays audio, so you stay off the user's desktop, play no sound and never steal focus or the cursor. Skip for pure unit tests, static checks or when the user asks to launch an app for their own use.
---

# Do not disturb

Stay off the user's desktop and play no sound whenever you run, test or capture an app or audio code.

- Never steal window focus or the cursor, and leave the user's keyboard input and clipboard untouched.
- Never trigger OS notifications or system sounds, and never change the user's volume, mute state, default audio device or OS notification settings, even temporarily.
- Use headless or offscreen mode first. When an app needs a real window, run the app, automation and capture on a hidden desktop or isolated display.
- Before running, even in headless mode or on a hidden desktop, disable or mute audio for the run or route it to a null audio device or file.
- If isolation is unavailable or fails, or captures come back blank, never fall back to the user's desktop or speakers. Stop, report why and ask before opening a visible window, triggering OS notifications or playing sound.
- When the user explicitly asks to see a window or notification, or to hear sound, allow only what they asked for and keep the other limits in place.
- When done, stop every process you started and its children, close any hidden desktop and remove any null audio device or temporary file you created.
