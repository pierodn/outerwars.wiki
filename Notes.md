# This is a thoughts-jot-down space

Purpose
- A C# arcade shooter game, like Bosconian and Defender
- developed with LEAN
- meant to re-exercize gdevice but with GPGPU graphics pipeline and volumetric rendering
- and produce the sub-modules:
  - Cross-platform window framework (C API).
  - Slang (C API).
  - Task<GPU> or Task<CPU> (C API) (problem: how to connect function, input, output)
  - ECS scenegraphs (C API)
    - As Collections of Task<GPU>
  - GPU computing exposed on a C API
    - this game GPGPU pipeline
      - Custom pipeline (generator, tessellator, fragment, post-process)
      - Generator
      - Tessellator planetary (mapping sphere to 6-faces cube)
      - Shadertoy style volumetric rendering (clouds, etc) fragment shader
      - Screenspace GI post-process
    - GLSL compute shaders (problem: how to nest GLSL in the host language)
  - Audio (C API)

 NOTE: C API is the door to access from C#, Python, Java, Rust, etc).
