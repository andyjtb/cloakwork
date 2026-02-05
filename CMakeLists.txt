cmake_minimum_required(VERSION 3.22)

project(demo VERSION 0.0.1)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(demo demo.cpp)
target_include_directories(demo PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
target_compile_options(demo PRIVATE
    # MSVC
    $<$<CXX_COMPILER_ID:MSVC>:/GR->      # Disable RTTI
    $<$<CXX_COMPILER_ID:MSVC>:/EHs-c->   # Disable exceptions

    # Clang/GCC
    $<$<CXX_COMPILER_ID:Clang,AppleClang,GNU>:-fno-rtti>
    $<$<CXX_COMPILER_ID:Clang,AppleClang,GNU>:-fno-exceptions>
    $<$<CXX_COMPILER_ID:Clang,AppleClang,GNU>:-fvisibility=hidden>
    $<$<CXX_COMPILER_ID:Clang,AppleClang,GNU>:-fvisibility-inlines-hidden>
)

target_link_options(demo PRIVATE
    # Clang/GCC - strip all symbols
    $<$<CXX_COMPILER_ID:Clang,AppleClang,GNU>:-Wl,-dead_strip>
    $<$<AND:$<CXX_COMPILER_ID:Clang,AppleClang,GNU>,$<PLATFORM_ID:Darwin>>:-Wl,-x>
    $<$<AND:$<CXX_COMPILER_ID:Clang,AppleClang,GNU>,$<NOT:$<PLATFORM_ID:Darwin>>>:-s>
)
