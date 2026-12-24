cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if ("${CMAKE_SYSTEM_NAME}" STREQUAL "iOS" OR IOS)
    set(CMAKE_OSX_ARCHITECTURES "arm64")
    # set(CMAKE_OSX_ARCHITECTURES "x86_64")
endif()
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(GDH VERSION 1.0.0)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)

add_library(${PROJECT_NAME} SHARED ${SOURCES})

target_compile_definitions(${PROJECT_NAME} PRIVATE IMGUI_DEFINE_MATH_OPERATORS)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Unable to find Geode SDK! Please define GEODE_SDK environment variable to point to Geode")
else()
    message(STATUS "Found Geode: $ENV{GEODE_SDK}")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

target_include_directories(${PROJECT_NAME} PRIVATE libs libs/imgui)

set(HAS_IMGUI ON)
add_subdirectory(libs/imgui)
CPMAddPackage("gh:prevter/gd-imgui-cocos#6383c75")

if (WIN32)
    add_subdirectory(libs/discord-rpc)
    target_link_libraries(${PROJECT_NAME} discord-rpc)
endif()

target_link_libraries(${PROJECT_NAME} imgui-cocos imgui)

if (ANDROID)
    set(FFMPEG_LIB_DIR "${CMAKE_SOURCE_DIR}/libs/ffmpeg/${ANDROID_ABI}")
    target_include_directories(${PROJECT_NAME} PRIVATE "${FFMPEG_LIB_DIR}/include")
    target_link_options(${PROJECT_NAME} PRIVATE "-Wl,-Bsymbolic")
    foreach (lib avcodec avformat avutil swresample swscale x264)
        if (NOT EXISTS "${FFMPEG_LIB_DIR}/lib${lib}.a")
            message(FATAL_ERROR "Missing Android FFmpeg library: ${FFMPEG_LIB_DIR}/lib${lib}.a")
        endif()
        list(APPEND GDH_FFMPEG_LIBS "${FFMPEG_LIB_DIR}/lib${lib}.a")
    endforeach()
    target_link_libraries(${PROJECT_NAME} PRIVATE ${GDH_FFMPEG_LIBS} z android log)
endif()

if (CMAKE_SYSTEM_NAME STREQUAL "iOS" OR IOS)
    target_compile_definitions(${PROJECT_NAME} PRIVATE GDH_RECORDER_UNAVAILABLE)
elseif (APPLE)
    find_package(FFMPEG REQUIRED)
    target_include_directories(${PROJECT_NAME} BEFORE PRIVATE ${FFMPEG_INCLUDE_DIRS})
    target_link_directories(${PROJECT_NAME} PRIVATE ${FFMPEG_LIBRARY_DIRS})
    target_link_libraries(${PROJECT_NAME} PRIVATE ${FFMPEG_LIBRARIES})
    target_link_libraries(${PROJECT_NAME}
        "-framework CoreVideo"
        "-framework CoreMedia"
        "-framework CoreFoundation"
        "-framework AVFoundation"
        "-framework AudioToolbox"
        "-framework Security"
        z
        iconv
        bz2
    )
endif()

setup_geode_mod(${PROJECT_NAME})

if(DEFINED ENV{CI})
    set_target_properties(
        ${PROJECT_NAME} PROPERTIES
        UNITY_BUILD ON
        UNITY_BUILD_BATCH_SIZE 45
        UNITY_BUILD_UNIQUE_ID "GEODE_UNITY_NS_ID"
    )

    set_target_properties(GeodeBindings PROPERTIES
        UNITY_BUILD_BATCH_SIZE 300
    )
endif()