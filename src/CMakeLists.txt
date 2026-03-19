cmake_minimum_required(VERSION 4.3)

project(cpp26 CXX)

set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
#set(CMAKE_CXX_MODULE_STD ON)

if(NOT CMAKE_TOOLCHAIN_FILE)
  message(FATAL_ERROR "Please set CMAKE_TOOLCHAIN_FILE with your VCPKG")
endif()

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_SOURCE_DIR}/../dist)

find_package(cpptrace CONFIG REQUIRED)

# extern
set(EXTERN_INCLUDES ${PROJECT_SOURCE_DIR}/extern)
add_subdirectory(extern)

# client
add_subdirectory(client)

