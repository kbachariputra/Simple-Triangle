# Set minimum version and project name
cmake_minimum_required(VERSION 3.14)
project(SimpleTriangle)

# Specify which C++ version to use
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw
    GIT_TAG 3.3.8
)
FetchContent_MakeAvailable(glfw)

find_package(OpenGL REQUIRED)

add_executable(MyGame main.cpp)

target_link_libraries(MyGame PRIVATE glfw OpenGL::GL)

if(WIN32)
    set(CMAKE_EXE_LINKER_FLAGS "-static -static-libgcc -static-libstdc++")
endif()