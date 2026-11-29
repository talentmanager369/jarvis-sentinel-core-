# jarvis-sentinel-core-


jarvis-sentinel-core/
├── .github/
│   └── workflows/
│       └── ci-pipeline.yml         # Automated multi-platform build & test actions
├── backend/
│   ├── sentinel-core-api/          # Central Sentinel Project aggregator & policy engine
│   └── openapi/
│       └── openapi-sentinel-sync.yaml
├── mobile/
│   ├── android/                    # Android Jarvis Core (Kotlin / Jetpack Compose)
│   │   ├── app/src/main/java/com/sentinel/jarvis/core/
│   │   ├── app/src/main/java/com/sentinel/jarvis/security/PromptSanitizerEngine.kt
│   │   └── app/src/main/java/com/sentinel/jarvis/sync/SentinelSyncManager.kt
│   └── ios/                        # iOS / Swift Client Core (SwiftUI + CoreML Guard)
│       ├── JarvisSentinelCore/
│       └── JarvisSentinelCoreTests/
├── desktop/
│   └── electron-node/              # Cross-platform desktop agent daemon (Node.js/Python)
└── README.md
