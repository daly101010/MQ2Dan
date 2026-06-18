# Generated from MQ2DanNet.vcxproj
# This file is designed to work with add_subdirectory()

# ---------------------------------------------------------------------
# Props file includes
# ---------------------------------------------------------------------
include("../../../src/Plugin.cmake")

# ---------------------------------------------------------------------
# Header files
# ---------------------------------------------------------------------
set(MQ2DanNet_HEADERS
    "deps/archive/archive.h"
    "resource.h"
)

source_groups("Header Files" ${MQ2DanNet_HEADERS})

# ---------------------------------------------------------------------
# Other files
# ---------------------------------------------------------------------
set(MQ2DanNet_OTHERFILES
    "MQ2DanNet.rc"
    ".clang-format"
    "../README.MD"
)

source_group("Resource Files" FILES ${MQ2DanNet_OTHERFILES})

# ---------------------------------------------------------------------
# Source files
# ---------------------------------------------------------------------
set(MQ2DanNet_SOURCES
    "MQ2DanNet.cpp"
)

source_groups("Source Files" ${MQ2DanNet_SOURCES})

# ---------------------------------------------------------------------
# Target definition
# ---------------------------------------------------------------------
add_library(MQ2DanNet SHARED
    ${MQ2DanNet_HEADERS}
    ${MQ2DanNet_OTHERFILES}
    ${MQ2DanNet_SOURCES}
)

set_target_properties(MQ2DanNet PROPERTIES FOLDER "external")

# ---------------------------------------------------------------------
# Apply props file configurations
# ---------------------------------------------------------------------
target_Plugin_props(MQ2DanNet)

# ---------------------------------------------------------------------
# Preprocessor definitions
# ---------------------------------------------------------------------
target_compile_definitions(MQ2DanNet PRIVATE
    "CZMQ_STATIC"
    "CZMQ_BUILD_DRAFT_API"
    "LOCAL_BUILD"
    "ZYRE_STATIC"
    "MQ2DANNET_NODE_EXPORTS"
    "ZMQ_BUILD_DRAFT_API"
    "ZMQ_STATIC"
    "ZYRE_BUILD_DRAFT_API"
)

# ---------------------------------------------------------------------
# Include directories
# ---------------------------------------------------------------------
target_include_directories(MQ2DanNet PRIVATE
    "${CMAKE_CURRENT_LIST_DIR}/deps/archive"
)

# ---------------------------------------------------------------------
# Compiler options
# ---------------------------------------------------------------------
target_compile_options(MQ2DanNet PRIVATE
    "$<$<CONFIG:Debug>:/MTd>"
)

# ---------------------------------------------------------------------
# Library directories
# ---------------------------------------------------------------------
target_link_directories(MQ2DanNet PRIVATE
    "${CMAKE_CURRENT_LIST_DIR}/"
    "$<$<CONFIG:Release>:${CMAKE_BINARY_DIR}/vcpkg_installed/${VCPKG_TARGET_TRIPLET}/lib>"
    "$<$<CONFIG:Debug>:${CMAKE_BINARY_DIR}/vcpkg_installed/${VCPKG_TARGET_TRIPLET}/debug/lib>"
)

# ---------------------------------------------------------------------
# Link libraries
# ---------------------------------------------------------------------
target_link_libraries(MQ2DanNet PRIVATE
    "$<$<CONFIG:Release>:libzmq-mt-s-4_3_5.lib>"
    "libzyre.lib"
    "iphlpapi.lib"
    "libczmq.lib"
    "ws2_32.lib"
    "$<$<CONFIG:Debug>:libzmq-mt-sgd-4_3_5.lib>"
    "rpcrt4.lib"
)

# ---------------------------------------------------------------------
# Linker options
# ---------------------------------------------------------------------
target_link_options(MQ2DanNet PRIVATE
    "/SUBSYSTEM:WINDOWS"
)

# ---------------------------------------------------------------------
# PRE_BUILD events
# ---------------------------------------------------------------------

add_custom_command(TARGET MQ2DanNet PRE_BUILD
    COMMAND powershell.exe -ExecutionPolicy Bypass -NoProfile -NonInteractive -File "${CMAKE_SOURCE_DIR}/tools/build_scripts/Plugin_Versioning.ps1" -ProjectName "${PROJECT_NAME}" -ProjectDirectory "${CMAKE_CURRENT_SOURCE_DIR}/"
    COMMENT "Updating version resource for ${PROJECT_NAME}..."
    VERBATIM
)

# ============================================================================
# MANUAL CONVERSION NOTES
# ============================================================================
#
# - Review and adjust as needed
