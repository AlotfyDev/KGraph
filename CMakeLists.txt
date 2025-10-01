cmake_minimum_required(VERSION 3.15)

# Project information
project(KGraph
    VERSION 1.0.0
    DESCRIPTION "Hierarchical Knowledge Graph System for Semantic Document Processing"
    LANGUAGES CXX
)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Set build type if not specified
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()

# Compiler flags
add_compile_options(
    -Wall
    -Wextra
    -Wpedantic
    $<$<CONFIG:Debug>:-g>
    $<$<CONFIG:Release>:-O3>
)

# Include directories
include_directories(${CMAKE_CURRENT_SOURCE_DIR})

# SupportingTypes library (dependency for KGraph)
set(SUPPORTING_SOURCES
    SupportingTypes/EAttributeContentType.hpp
    SupportingTypes/EAttributeType.hpp
    SupportingTypes/EKGNodeType.hpp
    SupportingTypes/EKGPathType.hpp
    SupportingTypes/EKGRelation.hpp
    SupportingTypes/KGBaseNode.cpp
    SupportingTypes/KGBaseNode.hpp
    SupportingTypes/KGEdge.cpp
    SupportingTypes/KGEdge.hpp
    SupportingTypes/KGPath.cpp
    SupportingTypes/KGPath.hpp
    SupportingTypes/KGStructuredAttribute.cpp
    SupportingTypes/KGStructuredAttribute.hpp
    SupportingTypes/NodePipelineManager.cpp
    SupportingTypes/NodePipelineManager.hpp
    SupportingTypes/GraphOrchestrator.cpp
    SupportingTypes/GraphOrchestrator.hpp
)

# KGraph core sources
set(KGRAPH_SOURCES
    KGraph/KGraph.cpp
    KGraph/KGraph.hpp
)

# Create SupportingTypes static library
add_library(SupportingTypes STATIC ${SUPPORTING_SOURCES})

# Create KGraph static library
add_library(KGraph STATIC ${KGRAPH_SOURCES})

# Link KGraph with SupportingTypes
target_link_libraries(KGraph PUBLIC SupportingTypes)

# Set target properties
set_target_properties(SupportingTypes PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
    OUTPUT_NAME "supporting_types"
)

set_target_properties(KGraph PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION 1
    OUTPUT_NAME "kgraph"
)

# Installation
install(TARGETS SupportingTypes KGraph
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)

install(DIRECTORY SupportingTypes/ KGraph/
    DESTINATION include/KGraph
    FILES_MATCHING PATTERN "*.hpp"
)

# Enable testing
option(BUILD_TESTS "Build tests" OFF)
if(BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

# Doxygen documentation (optional)
option(BUILD_DOCS "Build documentation" OFF)
if(BUILD_DOCS)
    find_package(Doxygen)
    if(DOXYGEN_FOUND)
        configure_file(${CMAKE_CURRENT_SOURCE_DIR}/Doxyfile.in
                      ${CMAKE_CURRENT_BINARY_DIR}/Doxyfile @ONLY)
        add_custom_target(doc
            ${DOXYGEN_EXECUTABLE} ${CMAKE_CURRENT_BINARY_DIR}/Doxyfile
            WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
            COMMENT "Generating API documentation with Doxygen" VERBATIM
        )
    endif(DOXYGEN_FOUND)
endif(BUILD_DOCS)

# Package configuration
include(CMakePackageConfigHelpers)
write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/KGraphConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY AnyNewerVersion
)

configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/KGraphConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/KGraphConfig.cmake"
    INSTALL_DESTINATION lib/cmake/KGraph
    PATH_VARS CMAKE_INSTALL_INCLUDEDIR
)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/KGraphConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/KGraphConfigVersion.cmake"
    DESTINATION lib/cmake/KGraph
)

# Print configuration summary
message(STATUS "KGraph Configuration Summary:")
message(STATUS "  Version: ${PROJECT_VERSION}")
message(STATUS "  Build type: ${CMAKE_BUILD_TYPE}")
message(STATUS "  C++ Standard: ${CMAKE_CXX_STANDARD}")
message(STATUS "  Build tests: ${BUILD_TESTS}")
message(STATUS "  Build docs: ${BUILD_DOCS}")
message(STATUS "  Install prefix: ${CMAKE_INSTALL_PREFIX}")