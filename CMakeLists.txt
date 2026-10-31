cmake_minimum_required(VERSION 4.3)
project(MyFS CXX)

set(CMAKE_CXX_STANDARD 20)

add_executable(MyFS)

target_sources(MyFS PRIVATE
        src/main.cpp
)

target_include_directories(MyFS PRIVATE
        include
)