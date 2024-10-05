![image](https://github.com/user-attachments/assets/4581e45b-76d5-4e88-91d8-4a2f0cdd143a)

# Codenames

- **Gdevice** is the codename of a long-journey coding project that took me from 3D graphics programming in OpenGL SC 1.0.1 to shaders, procedural generation and GPU computing.
The name Gdevice doesn't really stand for anything specific. You can think of it as "game device" or "generation device" or "GPU device", but I never cared about spending a minute to define what it can stand for.
- **Gdevice2** is the attempt to reboot that project as a lightweight GPGPU layer alternative.
- **Outerwars** is another name for gdevice2 with emphasis on the showcase demo that is planned to be a videogame.
  - The proposed game would be a modern representation of arcade games like Bosconian and Defender.
  - Realized with fragment shader using OpenGL compute shader, that would imply to reconceive the Graphics pipeline.
  - Catch the opportunity to make a space fps games exciting like Doom Ethernal : )

# TODO
- [X] Decide whether this code must be C++ or can also be C# or something else.
  - [X] Is it worth compromising C++ expressivity to provide a C API library that can be used by other languages? => NO
  - [X] Use CppSharp to generate the glue code for C# ? => Maybe
  - [X] Not worth it => Just use C++
- [ ] Explore how CPU and GPU multi-threading can blend smoothly in code.
  - [ ] Use C++11 or implement a C+03 version (VS2008) of std::thread.
    - [ ] No lamda. But manages functor parameters.
  - [ ] Make a GPU version that takes GLSL code.
  - [ ] Window class (Gdevice C++).
  - [ ] Return some pixel buffer?
  - [ ] Use a CPU thread to write to it.
- [ ] Little projects: 
  - [ ] `gd::thread t1(cpuFunction, params); t1.join();`
  - [ ] `gd::thread t2(gpuFunction, params); t2.join();`
  - [ ] Persistent variables: `Param width("configuration/window/width") = "720px";`
  - [ ] [Github CI/CD](https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/)




===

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
