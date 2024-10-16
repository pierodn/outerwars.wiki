![image](https://github.com/user-attachments/assets/4581e45b-76d5-4e88-91d8-4a2f0cdd143a)

# Codenames

- **Gdevice** is the codename of a long-journey coding project that took from 3D graphics programming in fixed pipeline (OpenGL SC 1.0.1) to shaders, procedural generation and GPU computing.
The name Gdevice doesn't really stand for anything specific. You can think of it as "game device" or "generation device" or "GPU device", but I never cared about spending a minute to define what it can stand for.
- **Gdevice2** is the attempt to reboot that project as a lightweight GPGPU layer alternative for videogames, mining, AI, quantu computing, simulations, etc., in C++.
- **Outerwars** is the videogame showcase, and someway is another name for gdevice2:
  - Modern representation of arcade games like Bosconian and Defender
  - Graphics pipeline realized by OpenGL compute shaders:
    - generator => tessellator => clipper => raster = fragment => post-process

# Plan
- [X] Resolved dilemma C++ or C# (C API limitations, etc) => `C++`
- [ ] Steps:
  - [ ] `gd::array` can be VBO or PBO and input/output for CPU/GPU functions [TBD] 
  - [ ] `gd::window` extends gd::array
    - [ ] game-loop writing in the gd::array like in **pixeltoaster**: [BitBlt](https://stackoverflow.com/questions/10036527/render-buffer-on-screen-in-windows) [std::thread](https://www.linkedin.com/pulse/thread-creation-using-c-std-amit-nadiger/)
    - [ ] game-loop writing in the gd::array like in **fragmentshader** (OpenGL computer shader).
  - [ ] Blending CPU and GPU code smoothly:
    - [ ] `gd::GLSL`, write CPU code that looks like GPU code [needs preprocessing].
    - [ ] `gd::thread`, C++03 implementation of std::thread that works with both CPU and GPU functions.
      - [ ] `gd::thread t1(cpuFunction, params); ... t1.join();`
      - [ ] `gd::thread t2(gpuFunction, params); ... t2.join();`
        - [ ] Compute shader pre-processor
  - [ ] `gd::log`
  - [ ] `gd::param`, parameters persistence directable to file or registry.
    - [ ] `gd::param width("configuration/window/width") = "720px";`
    - [ ] gd::param should also manage *bitmap* persistance ?
  - ECS scenegraph
    - [ ] Decide what should run in sequence or in parallel.
    - [ ] As Collections of Task<GPU> ? [TBD]
    - [ ] Terrain: clipmap and heightmap nodes
- [ ] [Github CI/CD](https://github.blog/enterprise-software/ci-cd/build-ci-cd-pipeline-github-actions-four-steps/)
  - [ ] Building
  - [ ] Testing
  - [ ] Code analysis

