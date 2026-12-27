# PC Control Center: build kit

Personal Android app + small PC agent. LAN only, no cloud, no backend.

## Free tools
| Need | Tool |
|---|---|
| AI agent | Google Antigravity, free Individual plan (weekly agent quota) |
| IDE, emulator, ADB | Android Studio |
| PC agent | Python 3.11+ (standard library only) |
| Version control | Git |
| Install on phone | USB or wireless debugging, `adb` |

Pricing and quotas change, so check them before starting.

## Start
1. Install the tools. On the phone, enable Developer options and USB debugging.
2. Make an empty folder, run `git init`, and put these .md files in it.
3. Open the folder in Antigravity and send:
   > Read AGENTS.md, SPEC.md, ARCHITECTURE.md, API.md and PHASES.md. Do Phase 1 only, then stop.
4. Open the project in Android Studio, build, and run it on your phone.
5. Check the phase's "Done when" list. Commit. Then send `go`.

## When something breaks
Paste the **full** error and say: "Fix only this error. Do not change unrelated files."

## Save quota
- One phase per chat session. The files carry the context.
- Build in Android Studio yourself instead of asking the agent to retry blindly.
- Commit after every working step so you can roll back.

## Safety
Never paste real secrets, PINs or personal files into a free AI tool.
