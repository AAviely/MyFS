add_executable(mkfs.MyFS)

target_sources(mkfs.MyFS PRIVATE
        src/main.cpp
)

target_include_directories(mkfs.MyFS PRIVATE
        include
)