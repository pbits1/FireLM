# FireLM — Product & Technical NorthStar

## Product DNA
- **Description**: Ultra-fast, private, 100% offline LLM chat application for Android powered by llama.cpp, ARM NEON / KleidiAI, and Mali/Adreno Vulkan GPU acceleration.
- **Motive / Soul**: Silky, native-feeling, Apple/Minimalist on-device intelligence that operates in Airplane Mode with zero telemetry or cloud reliance.
- **Goals**:
  - Sub-second TTFT and maximum tok/s decode on modern ARM64 mobile chipsets.
  - Rock-solid zero-crash execution under low memory / low resource constraints.
  - Clean monochromatic UI with dark/light themes, streaming Markdown, thinking traces, and accurate telemetry.
- **Target User & Vibe**: Power users, developers, privacy enthusiasts who demand high performance and clean craftsmanship.
- **Anti-Goals**: No cloud dependencies, no invasive tracking, no clunky bloatware UI.

## Technical Execution & Invariants
- **Architecture**:
  - C++ JNI bridge (`engine/src/main/cpp/llama_jni.cpp`) interfacing directly with vendored `llama.cpp`.
  - Android NDK CMake with KleidiAI NEON + Vulkan GPU backend.
  - Jetpack Compose M3 UI with reactive ViewModels, coroutines, and foreground download service.
- **Critical Invariants**:
  - 100% offline buildability (`./build-apk.sh debug` must succeed without network).
  - Memory safety: Clean release of llama context/model pointers and ParcelFileDescriptors on model switch or eject.
  - UTF-8 streaming integrity: Strict multi-byte prefix boundary check before JNI emission.

## Decisions Log
- **2026-10**: Vendored llama.cpp with KleidiAI and Vulkan support for ARM64.
- **2026-10**: Implemented prompt prefill and decode thread splitting, Q4_0 KV cache option, and speculative decoding.
