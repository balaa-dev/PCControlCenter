# Architecture

    app/src/main/java/<package>/
      AppContainer.kt, App.kt, MainActivity.kt
      data/    db/ (Room), repo/, secure/ (Keystore AES-GCM)
      domain/  models, status rules
      monitor/ checkers, UptimeWorker, notifications
      control/ WolSender, AgentClient
      transfer/ Ktor server, TransferService
      ui/      dashboard/, devices/, transfer/, settings/, theme/
    agent/     agent.py, config.example.json, README.md

## Data
- Target(id, name, type, address, port?, enabled, status, failCount)
- CheckResult(id, targetId, time, ok, latencyMs?, error?): index (targetId, time), delete after 24h
- Device(id, name, host, mac, agentPort, encryptedSecret?)

## Rules
- DOWN after N consecutive failures; notify once per change (down and recovery)
- Unique periodic work so it is never scheduled twice
- Each screen: one immutable UiState in a StateFlow; events go to the ViewModel
- WOL: 6 x 0xFF then the MAC 16 times; UDP port 9 to the subnet broadcast from the Wi-Fi interface
- TransferService: foreground service (dataSync) with Stop action; handle onTimeout

## Manifest
INTERNET, ACCESS_NETWORK_STATE, POST_NOTIFICATIONS, FOREGROUND_SERVICE,
FOREGROUND_SERVICE_DATA_SYNC. Cleartext HTTP must be allowed because LAN
addresses are entered by the user. Set allowBackup=false.
