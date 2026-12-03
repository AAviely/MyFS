cmake_minimum_required(VERSION 4.3)
project(MyFS LANGUAGES CXX)


set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)



# Targets
add_subdirectory(driver)
add_subdirectory(mkfs.MyFS)
