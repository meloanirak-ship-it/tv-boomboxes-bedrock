cmake_minimum_required(VERSION 3.22.1)
project(TVBoomboxes)

set(CMAKE_CXX_STANDARD 20)

add_library(TVBoomboxes SHARED
    src/main.cpp
)

find_library(log-lib log)

target_link_libraries(TVBoomboxes
    ${log-lib}
)
main.cpp, MyMod.cpp, manifest.json.in 
