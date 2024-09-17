Gdevice is a long journey through 3D graphics programming in OpenGl, procedural generation and GPU computing.
Gdevice2 is an attempt to reboot the project as a GPGPU alternative.
Outerwars is another name of this project.

# This is a thoughts-jot-down space for a early-work-in-progress project

Purpose
- An API to gain access to GPU computing from any language, starting with C#.
  - Applications: videogames, mining, AI, quantu computing, simulations, etc.
  - Showcase demo: A C# arcade shooter game, like Bosconian and Defender
- developed with LEAN
- meant to re-exercize gdevice but with GPGPU graphics pipeline and volumetric rendering
  - How a CUDA-like graphics pipeline compares with the OpenGL graphics pipeline? (tessellation, for example)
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
