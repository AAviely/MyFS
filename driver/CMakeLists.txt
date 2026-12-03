add_executable(MyFS.driver)

target_sources(MyFS.driver PRIVATE
        src/main.cpp
)

target_include_directories(MyFS.driver PRIVATE
        include
)