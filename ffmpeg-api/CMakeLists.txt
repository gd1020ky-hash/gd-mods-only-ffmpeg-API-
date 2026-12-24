cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)

# Keep the version in sync with mod.json
project(ffmpeg-api VERSION 2.1.1)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)
add_library(${PROJECT_NAME} SHARED ${SOURCES})
target_compile_definitions(${PROJECT_NAME} PRIVATE FFMPEG_API_EXPORTING)

if (NOT DEFINED ENV{GEODE_SDK})
    message(FATAL_ERROR "Unable to find Geode SDK! Please define GEODE_SDK environment variable to point to Geode")
else()
    message(STATUS "Found Geode: $ENV{GEODE_SDK}")
endif()

add_subdirectory($ENV{GEODE_SDK} ${CMAKE_CURRENT_BINARY_DIR}/geode)

# The FFmpeg headers live in include/ as well (libavcodec/, libavutil/, ...)
target_include_directories(${PROJECT_NAME} PRIVATE
    include
)

setup_geode_mod(${PROJECT_NAME})

if (ANDROID)
    if (NOT ANDROID_ABI STREQUAL "arm64-v8a" AND NOT ANDROID_ABI STREQUAL "armeabi-v7a")
        message(FATAL_ERROR "Unsupported Android ABI '${ANDROID_ABI}', expected arm64-v8a or armeabi-v7a.")
    endif()

    if (ANDROID_ABI STREQUAL "armeabi-v7a")
        # 64-bit file offsets on 32-bit ARM; requires Android API 24.
        target_compile_definitions(${PROJECT_NAME} PRIVATE __USE_FILE_OFFSET64)
    endif()

    # Android FFmpeg libraries are built per ABI by ffmpeg-android-maker.
    set(FFMPEG_LIB_DIR ${CMAKE_CURRENT_SOURCE_DIR}/lib/${ANDROID_ABI})
    set(FFMPEG_LIBS
        avcodec
        avformat
        avutil
        avfilter
        swresample
        swscale
        aom
        vpx
        x264
        x265
    )

    set(FFMPEG_LINK_LIBS)
    foreach (lib IN LISTS FFMPEG_LIBS)
        set(lib_path ${FFMPEG_LIB_DIR}/lib${lib}.a)
        if (NOT EXISTS ${lib_path})
            message(FATAL_ERROR "Missing FFmpeg library: ${lib_path}")
        endif()
        list(APPEND FFMPEG_LINK_LIBS ${lib_path})
    endforeach()

    target_link_libraries(${PROJECT_NAME} PRIVATE
        ${FFMPEG_LINK_LIBS}
        z
        android
        mediandk
        log
    )
else()
    # Desktop and iOS use the matching FFmpeg version from the vcpkg manifest.
    find_package(FFMPEG REQUIRED)
    target_include_directories(${PROJECT_NAME} BEFORE PRIVATE ${FFMPEG_INCLUDE_DIRS})
    target_link_directories(${PROJECT_NAME} PRIVATE ${FFMPEG_LIBRARY_DIRS})
    target_link_libraries(${PROJECT_NAME} PRIVATE ${FFMPEG_LIBRARIES})

    if (WIN32)
        target_link_libraries(${PROJECT_NAME} PRIVATE
            bcrypt
            crypt32
            gdi32
            mfuuid
            ole32
            oleaut32
            psapi
            secur32
            shlwapi
            strmiids
            user32
            uuid
            vfw32
            ws2_32
            usp10
            cfgmgr32
            rpcrt4
        )
    elseif (APPLE)
        target_link_libraries(${PROJECT_NAME} PRIVATE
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
endif()
