# EvoForge Core (`evoforge-core`)

Pure C++17 neuro-symbolic & on-device JEPA-1024 world-model core engine (`v13.38.5-vulkan-jepa1024-multisensor`) with Vulkan compute rollout shaders.

## Components

- **Core Engine & C ABI**: `evo_forge_v13_core.hpp`, `evo_forge_neural_ft.hpp`, `evoforge_abi.h`, `evoforge_abi.cpp`
- **JEPA-1024 On-Device World Model & Real-Frame Replay Buffer**: `evo_jepa_abi.hpp`, `evo_jepa_ondevice_trainer.hpp`, `evo_jepa_hybrid_predictor.hpp`, `evo_jepa_cognitive_loop.hpp`, `evo_jepa_encoder_ncnn.hpp`
- **25M-Param Routed Expert & INT4 Quantization**: `evo_jepa_large_model.hpp`
- **Vulkan Compute 256×15 Trajectory Rollout Pipeline**: `evo_jepa_vulkan_pipeline.hpp`, `shaders/rollout_efe.comp`, `shaders/efe_reduce.comp`
- **Regression Tests**: `host_abi_test.cpp`, `large_model_test.cpp`

## Build & Test (C++17)

```bash
cmake -S . -B build -DEVOFORGE_BUILD_TESTS=ON
cmake --build build -j
./build/evoforge_host_abi_test
./build/evoforge_large_model_test
```

## Compile Vulkan Compute Shaders

```bash
glslc shaders/rollout_efe.comp -o rollout_efe.comp.spv
glslc shaders/efe_reduce.comp -o efe_reduce.comp.spv
```
