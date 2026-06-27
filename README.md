# Triangle Editor (Environment Check)

**Course:** Gràfics i Visualització de Dades (GiVD) — Universitat de Barcelona, 2025-26
**Type:** Course starter project — toolchain / environment verification

## Overview

This is the Practicum 0 starter repository for the GiVD course at the Universitat de Barcelona. Its sole purpose is to verify that the C++ graphics toolchain — OpenGL, GLEW, GLFW3, ImGui, and glm — is correctly installed and functional on the student's machine. Successfully compiling and running this project confirms that the environment is ready for the course practicals.

## What it does

`main.cpp` opens an 800x600 window titled _Triangle Editor_ and:

- Renders a hardcoded triangle using **OpenGL 3.3 Core Profile** (VAO/VBO, inline GLSL shaders at `#version 330 core`).
- Displays an **ImGui** panel with a `ColorEdit3` widget that lets the user interactively change the triangle's fill color at runtime.
- Creates a `glm::vec3` for the initial color value and prints it to stdout, confirming that **glm** headers are reachable.

No other interaction or geometry is implemented; the scene is otherwise static.

## Dependencies

### System packages (must be installed separately)

| Library | macOS (Homebrew)    | Notes                                           |
| ------- | ------------------- | ----------------------------------------------- |
| OpenGL  | provided by the OS  | —                                               |
| GLEW    | `brew install glew` | CMakeLists.txt auto-detects the Homebrew prefix |
| GLFW3   | `brew install glfw` | Located via `pkg-config`                        |

> The `CMakeLists.txt` includes macOS/Homebrew-specific path detection for GLEW and relies on `pkg-config` to locate GLFW3. On other platforms, install the equivalent packages and adjust include/library paths accordingly.

### Bundled in `external/`

| Library   | Notes                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------- |
| **ImGui** | Includes `imgui_impl_glfw` and `imgui_impl_opengl3` backends; compiled directly into the executable |
| **glm**   | Header-only math library; no separate build step required                                           |

These are included in the repository and require no separate installation step.

## Build & Run

Requires **CMake >= 3.10** and a **C++17**-capable compiler.

```bash
# 1. Configure
cmake -B build

# 2. Build
cmake --build build

# 3. Run
./build/TriangleEditor
```

On a successful run a window appears showing a colored triangle and an ImGui panel in the corner. The console prints the initial color values, confirming that glm is linked correctly.

## Authors

Environment-setup project by Adrià Suárez Batllori ([@HadriX5](https://github.com/HadriX5)) and Alejandro Garbiras Orozco ([@AlejandroGarbirasOrozco](https://github.com/AlejandroGarbirasOrozco)).
