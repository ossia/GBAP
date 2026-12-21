cmake_minimum_required(VERSION 3.24 FATAL_ERROR)

project(score_addon_gbap LANGUAGES CXX)

# Use the Avendish the host (ossia score) provides; otherwise fetch it.
find_package(Avendish QUIET)
if(NOT Avendish_FOUND)
  include(FetchContent)
  FetchContent_Declare(
    Avendish
    GIT_REPOSITORY "https://github.com/celtera/avendish"
    GIT_TAG 64e1b98dbc227b7df079561b4aa9e66330e47263)
  FetchContent_Populate(Avendish)
  list(APPEND CMAKE_PREFIX_PATH "${avendish_SOURCE_DIR}")
  find_package(Avendish REQUIRED)
endif()

# Standalone Max/MSP externals link the static CRT (/MT) on Windows, as the
# official max-sdk-base requires: set it before the object library is created so
# every target of the external shares one runtime (mixing /MT and /MD trips MSVC
# with LNK2038). Inside ossia score (in-tree or through its SDK) the add-on is
# linked into score, which uses the DLL runtime (/MD), so it keeps the host's.
# (CMP0091 is NEW via cmake_minimum_required.)
if(MSVC AND AVND_ENABLE_MAX AND NOT COMMAND avnd_score_plugin_add)
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

avnd_addon_init(NAME score_addon_gbap)

avnd_addon_object(
  BASE score_addon_gbap C_NAME GBAP CLASS GBAP NAMESPACE spat
  SOURCES GBAP/GBAP.hpp GBAP/GBAPModel.hpp GBAP/GBAPModel.cpp GBAP/GridWidget.hpp GBAP/GBAPUi.hpp)

avnd_addon_object(
  BASE score_addon_gbap C_NAME matrix CLASS Matrix NAMESPACE spat
  SOURCES matrix/matrix.hpp matrix/matrixModel.hpp matrix/matrixModel.cpp matrix/matrixUi.hpp)

avnd_addon_object(
  BASE score_addon_gbap C_NAME multicursormanager CLASS MultiCursorManager NAMESPACE spat
  SOURCES MultiCursor/MultiCursor.hpp MultiCursor/MultiCursorModel.hpp MultiCursor/MultiCursorModel.cpp)

avnd_addon_object(
  BASE score_addon_gbap C_NAME pathgenerator CLASS PathGenerator NAMESPACE spat
  SOURCES PathGenerator/PathGenerator.hpp PathGenerator/PathGeneratorModel.hpp PathGenerator/PathGeneratorModel.cpp PathGenerator/PathGeneratorUi.hpp)

avnd_addon_object(
  BASE score_addon_gbap C_NAME Nodes CLASS Nodes NAMESPACE spat
  SOURCES Nodes/Nodes.hpp Nodes/NodesFalloff.hpp Nodes/NodesModel.hpp Nodes/NodesUi.hpp Nodes/NodesWidget.hpp)

avnd_addon_finalize(NAME score_addon_gbap UUID 1057641E-4253-4BD3-802B-09F063FF559C VERSION 1)

if(COMMAND score_optimize_in_debug_mode)
  score_optimize_in_debug_mode(${PROJECT_NAME})
endif()

if(SCORE_TESTING AND COMMAND score_add_test)
  score_add_test(score_addon_gbap_nodes_voronoi_test
    SOURCES tests/NodesVoronoiTest.cpp)
  target_include_directories(score_addon_gbap_nodes_voronoi_test PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}"
    "${SCORE_ROOT_SOURCE_DIR}/3rdparty/avendish/include")

  # What the Output port of the path generator carries in each of its modes,
  # and that the tick never reallocates once the sources are known.
  score_add_test(score_addon_gbap_path_generator_output_test
    SOURCES tests/PathGeneratorOutputTest.cpp
      PathGenerator/PathGeneratorModel.cpp
    PLUGINS score_addon_gbap)
  target_include_directories(score_addon_gbap_path_generator_output_test PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}")
endif()
