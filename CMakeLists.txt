cmake_minimum_required(VERSION 3.16)
project(evoforge_core LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(evoforge_core STATIC
    evoforge_abi.cpp
)

target_include_directories(evoforge_core PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)

target_compile_options(evoforge_core PRIVATE
    -O2
    -fno-rtti
    -fno-exceptions
    -Wall
    -Wextra
)

option(EVOFORGE_BUILD_TESTS "Build standalone C++17 regression tests" ON)
if(EVOFORGE_BUILD_TESTS)
    add_executable(evoforge_host_abi_test host_abi_test.cpp)
    target_link_libraries(evoforge_host_abi_test PRIVATE evoforge_core)
    target_compile_options(evoforge_host_abi_test PRIVATE -O2 -Wall -Wextra)

    add_executable(evoforge_large_model_test large_model_test.cpp)
    target_include_directories(evoforge_large_model_test PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
    target_compile_options(evoforge_large_model_test PRIVATE -O2 -Wall -Wextra)
endif()
