# This is a thoughts-jot-down space

Purpose
- A redo-it-better project.
- GPU computing exposed on a C API (being the C API the door to access from C#, Python, Java, Rust, etc).
- Game as showcase
  - Cross-platform window framework (C API).
  - Slang (C API).
  - Task<GPU> or Task<CPU> (C API) (problem: how to connect function, input, output)
  - ECS scenegraphs
    - Collections of Task<GPU>
  - Custom pipeline (tessellator, fragment, post-process) via GLSL computer shaders.
    - Planetary tessellator (mapping sphere to 6-faces cube)
    - Shadertoy style volumetric rendering (clouds, etc) fragment shader
    - Screenspace GI post-process
  - Arcade shooter, like Bosconian and Defender
