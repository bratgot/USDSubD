cmake_minimum_required(VERSION 3.16)
project(USDSubD LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# ==============================================================================
# Options
# ==============================================================================
option(USDSUBD_BUILD_TESTS "Build tests" OFF)

# ==============================================================================
# Nuke NDK
# ==============================================================================
# Auto-detect from NUKE_INSTALL_DIR env var, or set via -DNUKE_INSTALL_DIR=...
if(NOT NUKE_INSTALL_DIR)
    if(DEFINED ENV{NUKE_INSTALL_DIR})
        set(NUKE_INSTALL_DIR "$ENV{NUKE_INSTALL_DIR}")
    else()
        message(FATAL_ERROR
            "NUKE_INSTALL_DIR is not set.\n"
            "Please pass -DNUKE_INSTALL_DIR=/path/to/Nuke16.0vX or set the "
            "NUKE_INSTALL_DIR environment variable.")
    endif()
endif()

set(NUKE_INCLUDE_DIR "${NUKE_INSTALL_DIR}/include" CACHE PATH "Nuke header directory")

if(NOT EXISTS "${NUKE_INCLUDE_DIR}/DDImage/Op.h")
    message(FATAL_ERROR
        "Cannot find DDImage/Op.h in ${NUKE_INCLUDE_DIR}.\n"
        "Check that NUKE_INSTALL_DIR points to a valid Nuke installation.")
endif()

# Nuke ships its own stubs — collect them so we can link against DDImage
file(GLOB NUKE_LIBRARIES "${NUKE_INSTALL_DIR}/*.lib")        # Windows
file(GLOB NUKE_LIBRARIES_SO "${NUKE_INSTALL_DIR}/*.so")      # Linux
list(APPEND NUKE_LIBRARIES ${NUKE_LIBRARIES_SO})

# ==============================================================================
# Build the shared plugin (.dll / .so)
# ==============================================================================
add_library(${PROJECT_NAME} SHARED src/USDSubD.cpp)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${NUKE_INCLUDE_DIR}
)

target_link_libraries(${PROJECT_NAME} PRIVATE
    ${NUKE_LIBRARIES}
)

# Windows-specific flags
if(WIN32)
    target_compile_definitions(${PROJECT_NAME} PRIVATE
        FN_SHARED_EXPORT=__declspec\(dllexport\)
        _WIN32_WINNT=0x0601
    )
endif()

# ==============================================================================
# Install
# ==============================================================================
# Default install into ~/.nuke so Nuke picks it up automatically
if(NOT CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    # User explicitly set a prefix — respect it
else()
    if(WIN32)
        set(CMAKE_INSTALL_PREFIX "$ENV{USERPROFILE}/.nuke" CACHE PATH "" FORCE)
    else()
        set(CMAKE_INSTALL_PREFIX "$ENV{HOME}/.nuke" CACHE PATH "" FORCE)
    endif()
endif()

install(TARGETS ${PROJECT_NAME}
    LIBRARY DESTINATION .
    RUNTIME DESTINATION .
)
