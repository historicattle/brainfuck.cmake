cmake_minimum_required(VERSION 3.23)

include(src/brain.cmake)

if(NOT DEFINED CMAKE_ARGV3)
  message(FATAL_ERROR "Usage: cmake -P CMakeLists.txt <your brainfuck>\n")
endif()

run("${CMAKE_ARGV3}")
