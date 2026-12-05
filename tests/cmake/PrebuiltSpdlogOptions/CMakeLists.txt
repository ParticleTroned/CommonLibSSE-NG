cmake_minimum_required(VERSION 3.19)
project(PrebuiltSpdlogOptions NONE)
include("${CMAKE_CURRENT_LIST_DIR}/../../../cmake/Prebuilt.cmake")

add_library(spdlog::spdlog INTERFACE IMPORTED)

function(expect_options name definitions directories expected)
    set_target_properties(spdlog::spdlog PROPERTIES
        INTERFACE_COMPILE_DEFINITIONS "${definitions}"
        INTERFACE_INCLUDE_DIRECTORIES "${directories}")
    _commonlib_consumer_spdlog_options(actual)
    if(NOT actual STREQUAL expected)
        message(FATAL_ERROR "${name}: expected '${expected}', got '${actual}'")
    endif()
    message(STATUS "PASS ${name}")
endfunction()

expect_options("assigned target definitions"
    "SPDLOG_FMT_EXTERNAL=1;SPDLOG_WCHAR_TO_UTF8_SUPPORT=1" ""
    "SPDLOG_FMT_EXTERNAL,SPDLOG_WCHAR_TO_UTF8_SUPPORT")
expect_options("conditional target definitions cannot be discarded"
    "$<$<CONFIG:Release>:SPDLOG_USE_STD_FORMAT>" "" "UNKNOWN")
expect_options("conditional target includes cannot be discarded"
    "" "$<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>" "UNKNOWN")
expect_options("empty target properties" "" "" "")
