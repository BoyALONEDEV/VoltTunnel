# Android VPN App Spec (sing-box / Hysteria 2)
- Stack: Kotlin, Jetpack Compose, Coroutines/StateFlow, Android VpnService, `app/libs/libbox.aar` (sing-box).
- SDK: minSdk 24, targetSdk 34+.
- Protocol: Hysteria 2 (UDP, Salamander obfs, port hopping `20000:50000`, `hop_interval: 30s`).

## Hard Rules (Performance & Stability)
1. TUN: `stack: "mixed"`, MTU `1280`, IPv4 `172.19.0.1/30`, route `0.0.0.0/0`, DNS `1.1.1.1`, `sniff: true`, DNS `independent_cache: true`.
2. Socket Protection: Exclude own package in `VpnService.Builder` AND call `protect(fd)` in `libbox.PlatformInterface.autoDetectInterfaceControl(fd)`.
3. No JVM packet loop: Pass `detachFd()` directly to `libbox`.
4. Battery: Foreground service only. NO permanent `PARTIAL_WAKE_LOCK`.
5. Handover: Register `ConnectivityManager.NetworkCallback` to notify `libbox` immediately on network switch.
6. UI/Memory: Poll speed/ping stats ONLY in `Lifecycle.State.RESUMED`. Cap logs in a 500-line `ArrayDeque` ring buffer.
7. Build: Enable R8 (`isMinifyEnabled = true`, `isShrinkResources = true`) and ABI splits (`arm64-v8a`, `armeabi-v7a`) for release.
