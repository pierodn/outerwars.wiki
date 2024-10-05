![image](https://github.com/user-attachments/assets/4581e45b-76d5-4e88-91d8-4a2f0cdd143a)

# Codenames

- **Gdevice** is the codename of a long-journey coding project that took me from 3D graphics programming in OpenGL SC 1.0.1 to shaders, procedural generation and GPU computing.
The name Gdevice doesn't really stand for anything specific. You can think of it as "game device" or "generation device" or "GPU device", but I never cared about spending a minute to define what it can stand for.
- **Gdevice2** is the attempt to reboot that project as a lightweight GPGPU layer alternative for videogames, mining, AI, quantu computing, simulations, etc., in C++.
- **Outerwars** is another name for gdevice2 with emphasis on the showcase demo that is planned to be a videogame.
  - The proposed game would be a modern representation of arcade games like Bosconian and Defender.
  - Realized with fragment shader using OpenGL compute shader, that would imply to reconceive the graphics pipeline: generator => tessellator => fragment => post-process
  - Catch the opportunity to make a space fps games exciting like Doom Ethernal : )

# TODO
- [X] Decide whether this code must be C++ or can also be C# or something else.
  - [X] Is it worth compromising C++ expressivity to provide a C API library that can be used by other languages? => NO
  - [X] Use CppSharp to generate the glue code for C# ? => Maybe
- [ ] Sub-modules: 
  - [ ] `gd::window` : gd::array (some array that can be input/output for cpu/gpu functions [TBD])
  - [ ] `gd::thread`, a C++03 implementation of std::thread that works with both CPU and GPU functions.
    - [ ] `gd::thread t1(cpuFunction, params); t1.join();`
    - [ ] `gd::thread t2(gpuFunction, params); t2.join();`
  - [ ] `gd::GLSL` (SLANG).
  - [ ] `gd::log`
  - [ ] `gd::param`, parameters persistence directable to file or registry.
    - [ ] `gd::param width("configuration/window/width") = "720px";`
  - ECS scenegraphs (C API)
    - As Collections of Task<GPU> [TBD]
- [ ] [Github CI/CD](https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/)
  - [ ] Building
  - [ ] Testing
  - [ ] Code analysis

