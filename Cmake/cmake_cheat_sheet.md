CMake is not a compiler; it is a **build generator**. It doesn't compile code itself—it reads a script called `CMakeLists.txt` and produces native files for your actual build system (like Makefiles for GNU Make, or project files for Ninja and Visual Studio).

Here is a progressive step-by-step roadmap from simple basics to advanced multi-file architecture.

---

### Step 1: The Bare Minimum (Single File)

Create a file named `CMakeLists.txt` right next to your `main.cpp`.

```cmake
# 1. Minimum CMake version required
cmake_minimum_required(VERSION 3.15)

# 2. Project name and language
project(MyFirstProject LANGUAGES CXX)

# 3. Create an executable target from source files
add_executable(my_app main.cpp)

```

**How to run it in terminal:**

```bash
# Generate the build system inside a folder named 'build'
cmake -B build -S .

# Compile the code
cmake --build build

# Run the output
./build/my_app

```

* `-S .`: Points to the source directory (where `CMakeLists.txt` is).
* `-B build`: Tells CMake to place all intermediate build files inside a `build/` folder so your source code stays clean.

---

### Step 2: Enforcing C++ Standards & Adding Files

As your program grows, you need multiple `.cpp` files and standard C++ features (C++17, C++20).

```cmake
cmake_minimum_required(VERSION 3.15)
project(MultiFileProject LANGUAGES CXX)

# Specify C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# List all cpp files needed to build the binary
add_executable(my_app 
    src/main.cpp
    src/calculator.cpp
)

```

---

### Step 3: Including Header Directories

If you have a folder structure like:

```text
project/
├── CMakeLists.txt
├── include/
│   └── calculator.h
└── src/
    ├── calculator.cpp
    └── main.cpp

```

In `main.cpp`, you want to write `#include "calculator.h"` instead of `#include "../include/calculator.h"`. You tell CMake where to find headers using `target_include_directories`:

```cmake
cmake_minimum_required(VERSION 3.15)
project(HeaderProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)

add_executable(my_app 
    src/main.cpp 
    src/calculator.cpp
)

# Tell the target 'my_app' where its header files live
target_include_directories(my_app PRIVATE include)

```

---

### Step 4: Splitting into Libraries (The Modern Mental Model)

In professional C++, code is split into reusable libraries rather than throwing every `.cpp` file directly into `add_executable`.

Modern CMake treats projects as **Targets** (Executables or Libraries). Targets can depend on each other.

```cmake
cmake_minimum_required(VERSION 3.15)
project(LibraryProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)

# 1. Create a static library (.a on Linux, .lib on Windows)
add_library(math_engine STATIC 
    src/calculator.cpp
)

# 2. Tell the library where its headers are
target_include_directories(math_engine PUBLIC include)

# 3. Create the executable
add_executable(my_app src/main.cpp)

# 4. Link the library to the executable
target_link_libraries(my_app PRIVATE math_engine)

```

#### What does `PRIVATE`, `PUBLIC`, and `INTERFACE` mean?

This is the single most important concept in Modern CMake:

* **`PRIVATE`**: "Only this target needs it." (e.g., An internal `.cpp` implementation detail).
* **`PUBLIC`**: "This target needs it, AND anyone who links against this target needs it too."
* Because `math_engine` marks `include` as `PUBLIC`, `my_app` automatically inherits access to the `include/` folder without needing to call `target_include_directories` again!


* **`INTERFACE`**: "I don't need it to compile myself (like a header-only library), but whoever links against me needs it."

---

### Step 5: Build Types (Debug vs. Release) & Compiler Warnings

You can control optimizations, debug flags, and compiler warnings per target:

```cmake
cmake_minimum_required(VERSION 3.15)
project(FlagsProject LANGUAGES CXX)

add_executable(my_app src/main.cpp)

# Add compiler warnings cleanly to this target
target_compile_options(my_app PRIVATE -Wall -Wextra -Wpedantic)

# Add preprocessor defines (equivalent to #define VERSION_STR "1.0")
target_compile_definitions(my_app PRIVATE VERSION_STR="1.0")

```

**Switching Build Modes:**

```bash
# Debug: Includes '-g', turns off optimizations
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build

# Release: Turns on '-O3', strips debug overhead
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build

```

---

### Step 6: External Dependencies (`find_package`)

To link standard system libraries (like POSIX Threads `pthread` or system packages):

```cmake
cmake_minimum_required(VERSION 3.15)
project(ThreadingProject LANGUAGES CXX)

# Find the threads package on the system
find_package(Threads REQUIRED)

add_executable(my_app src/main.cpp)

# Link threads: Handles '-pthread' or OS-specific flags automatically
target_link_libraries(my_app PRIVATE Threads::Threads)

```

---

### Step 7: Automatic Dependency Fetching (`FetchContent`)

Modern CMake can automatically clone and integrate Git libraries (e.g., GoogleTest, Catch2, or JSON parsers) without installing them globally:

```cmake
cmake_minimum_required(VERSION 3.15)
project(FetchProject LANGUAGES CXX)

include(FetchContent)

# 1. Declare the GitHub repository
FetchContent_Declare(
    nlohmann_json
    GIT_REPOSITORY https://github.com/nlohmann/json.git
    GIT_TAG        v3.11.3
)

# 2. Download and configure it automatically
FetchContent_MakeAvailable(nlohmann_json)

# 3. Create your app and link the library directly
add_executable(my_app src/main.cpp)
target_link_libraries(my_app PRIVATE nlohmann_json::nlohmann_json)

```

---

### Step 8: Multi-Directory Real-World Structure

For large projects, you split your project into subfolders, each with its own `CMakeLists.txt`:

```text
my_project/
├── CMakeLists.txt         # Root file
├── app/
│   ├── CMakeLists.txt     # App build script
│   └── main.cpp
└── engine/
    ├── CMakeLists.txt     # Engine library build script
    ├── include/
    │   └── engine.h
    └── src/
        └── engine.cpp

```

**Root `CMakeLists.txt`:**

```cmake
cmake_minimum_required(VERSION 3.15)
project(BigProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Process subdirectories
add_subdirectory(engine)
add_subdirectory(app)

```

**`engine/CMakeLists.txt`:**

```cmake
add_library(engine STATIC src/engine.cpp)
target_include_directories(engine PUBLIC include)

```

**`app/CMakeLists.txt`:**

```cmake
add_executable(app_cli main.cpp)
# Link the engine defined in the sibling folder
target_link_libraries(app_cli PRIVATE engine)

```

---

### Cleaning and Rebuilding

The cleanest, cross-platform way to clean and rebuild a CMake project (works with Make, Ninja, Visual Studio, etc.) is using the `--clean-first` flag from your project root:

```bash
cmake --build build --clean-first
```

*(Replace `build` with the name of your actual build directory.)*

**Other Common Ways:**

1. **Clean and build in two separate steps**
   If you want to run them individually:
   ```bash
   # Clean only
   cmake --build build --target clean

   # Build only
   cmake --build build
   ```

2. **Full "hard clean" (wipes CMake cache)**
   `--clean-first` only deletes compiled object files and binaries; it keeps `CMakeCache.txt`. If you changed `CMakeLists.txt`, switched compilers, or added/removed dependencies, delete the build folder and reconfigure from scratch:
   ```bash
   # Linux / macOS
   rm -rf build && cmake -B build && cmake --build build

   # Windows (PowerShell)
   Remove-Item -Recurse -Force build; cmake -B build; cmake --build build
   ```

3. **Multi-config generators (Visual Studio / Xcode)**
   If you are using a multi-configuration generator, specify the build type with `--config`:
   ```bash
   cmake --build build --config Release --clean-first
   ```

4. **Speed up the rebuild**
   Add `-j` to compile in parallel across all available CPU cores:
   ```bash
   cmake --build build --clean-first -j
   ```

---

### Quick Syntax Summary Table

| What You Want To Do | CMake Command |
| --- | --- |
| Create a runnable program | `add_executable(name file.cpp)` |
| Create a library | `add_library(name STATIC file.cpp)` |
| Set C++ Standard | `set(CMAKE_CXX_STANDARD 20)` |
| Add include folder | `target_include_directories(target PUBLIC/PRIVATE dir)` |
| Link a library or dependency | `target_link_libraries(target PRIVATE lib_name)` |
| Add warning/compiler flags | `target_compile_options(target PRIVATE -Wall)` |
| Include a subfolder | `add_subdirectory(folder_name)` |
| Find system libraries | `find_package(LibraryName REQUIRED)` |