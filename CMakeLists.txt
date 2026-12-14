cmake_minimum_required(VERSION 3.20)

project(SnakeGame LANGUAGES C CXX)

# ---------------------------------------------------------------------------
# Language standard
# ---------------------------------------------------------------------------
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Default to a Release build for single-config generators (Makefiles, Ninja)
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# ---------------------------------------------------------------------------
# raylib (downloaded automatically, pinned, built as a static library)
# ---------------------------------------------------------------------------
include(FetchContent)

set(RAYLIB_VERSION 5.5)

# raylib options must be set before FetchContent_MakeAvailable
set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
set(BUILD_EXAMPLES   OFF CACHE BOOL "" FORCE)
set(BUILD_GAMES      OFF CACHE BOOL "" FORCE)

FetchContent_Declare(
    raylib
    URL https://github.com/raysan5/raylib/archive/refs/tags/${RAYLIB_VERSION}.tar.gz
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE
)
FetchContent_MakeAvailable(raylib)

# ---------------------------------------------------------------------------
# Game executable
# ---------------------------------------------------------------------------
add_executable(SnakeGame snake.cpp)

# raylib's target already carries its platform link deps
# (X11/GL/pthread on Linux, winmm/gdi32/opengl32 on Windows, Cocoa/IOKit/OpenGL on macOS)
target_link_libraries(SnakeGame PRIVATE raylib)

if(MSVC)
    # Use the static MSVC runtime so the .exe has no VC++ redistributable dependency
    set_property(TARGET SnakeGame PROPERTY
        MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

# ---------------------------------------------------------------------------
# Assets: the game loads "Graphics/..." and "Sounds/..." relative to the
# working directory, so copy them next to the executable after each build.
# ---------------------------------------------------------------------------
add_custom_command(TARGET SnakeGame POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_SOURCE_DIR}/Graphics $<TARGET_FILE_DIR:SnakeGame>/Graphics
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_SOURCE_DIR}/Sounds   $<TARGET_FILE_DIR:SnakeGame>/Sounds
    COMMENT "Copying game assets next to the executable"
)

# Make Visual Studio run the game from the folder that contains the assets
set_property(TARGET SnakeGame PROPERTY
    VS_DEBUGGER_WORKING_DIRECTORY $<TARGET_FILE_DIR:SnakeGame>)
