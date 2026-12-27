# Phases

After each: files list, 3-bullet summary, STOP, wait for "go".

## 1. Scaffold
Project, version catalog, theme, navigation, AppContainer.
**Done when:** app installs and all tabs and Settings open.

## 2. Data
Room, repositories, Keystore encryption, Settings CRUD with validation.
**Done when:** targets and devices survive an app restart; unit tests pass.

## 3. Monitor
HTTP/TCP/ping checkers, worker, notifications, Dashboard with 24h history.
**Done when:** stopping a test server gives one "down" alert, restarting gives one "recovered".

## 4. Control
`agent/` first, then request signing, AgentClient, WOL, Devices screen.
**Done when:** shared HMAC test vector passes in Kotlin and Python; scripts and
clipboard work; a sleeping PC wakes.

## 5. Transfer
Ktor server, PIN, web page, foreground service, Transfer screen.
**Done when:** a 500 MB file goes both ways with matching checksums; wrong PIN locks.

## 6. Polish
Empty/error/loading states, accessibility, app icon, release build with R8,
signing steps (keystore kept out of Git), final README.
**Done when:** the release APK passes all checks above on a real phone.
