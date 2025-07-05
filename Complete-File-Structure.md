
```
legion2/
├── src-tauri/
│   ├── migrations/
│   │   └── 001_initial_schema.sql          ← ONLY the SQL schema
│   ├── src/
│   │   ├── database/
│   │   │   ├── mod.rs                      ← Module declarations
│   │   │   ├── models.rs                   ← Host, Port, Vulnerability structs
│   │   │   └── operations.rs               ← Database operations only
│   │   ├── scanning/
│   │   │   ├── mod.rs                      ← Module declarations  
│   │   │   ├── coordinator.rs              ← Scanner logic only
│   │   │   └── events.rs                   ← Event streaming system
│   │   ├── commands/
│   │   │   ├── mod.rs                      ← Module declarations
│   │   │   ├── scan_commands.rs            ← Tauri scan commands
│   │   │   ├── host_commands.rs            ← Tauri host commands
│   │   │   └── event_commands.rs           ← Tauri event commands
│   │   ├── lib.rs                          ← Library exports
│   │   └── main.rs                         ← Application setup
│   ├── Cargo.toml
│   └── tauri.conf.json
├── src/
│   ├── types/
│   │   ├── host.ts                         ← Host types & interfaces
│   │   ├── scanning.ts                     ← Scanning types
│   │   ├── network.ts                      ← Network topology types
│   │   └── events.ts                       ← Event streaming types
│   ├── components/
│   │   └── [your existing components]
│   ├── stores/
│   │   ├── hostStore.ts                    ← Enhanced host store
│   │   ├── scanStore.ts                    ← Scanning state
│   │   └── eventStore.ts                   ← Event streaming store
│   └── utils/
│       ├── database.ts                     ← Frontend DB utilities
│       └── events.ts                       ← Event handling utilities
```
