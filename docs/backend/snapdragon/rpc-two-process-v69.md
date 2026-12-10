# Experiment: two processes with one HTP session each (Hexagon v69, negative result)

Goal: get a second FastRPC mapping window on a Snapdragon 8 Gen 1 by running `ggml-rpc-server` with HTP0 in one
process and `llama-server` with Vulkan0 and HTP0 in another. No source change is needed for the build.

## Build

Android arm64 preset with `-DGGML_RPC=ON -DGGML_VULKAN=ON -DGGML_CPU_KLEIDIAI=ON -DGGML_OPENCL_EMBED_KERNELS=ON`.

## Intended run (the RPC server has no authentication: bind to 127.0.0.1 only)

    GGML_DISABLE_VULKAN=1 GGML_HEXAGON_VTCM_SIZE=4M ./ggml-rpc-server -d HTP0 -H 127.0.0.1 -p 50052
    GGML_HEXAGON_VTCM_SIZE=4M ./llama-server --rpc 127.0.0.1:50052 -dev Vulkan0,HTP0,RPC0 -ts a,b,c -fit off -ngl 99

## Result (2026-12-10)

Not usable as is. Independently of RPC, a second process cannot start an HTP session while another one holds it
(`HTP0 failed to start session: 0x80000402`), also with `GGML_HEXAGON_VTCM_SIZE=4M` in both. The RPC server run
itself did not get as far as a measurement (`Failed to create server socket`, then `invalid device: RPC0`).

Known obstacles from reading the code, not tested: the DSP side always requests HMX when allocating VTCM and v69
never releases it; weights retiled in place by HTP are not tracked across RPC graphs.
