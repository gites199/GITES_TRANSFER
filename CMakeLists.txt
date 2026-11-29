
cmake_minimum_required(VERSION 3.16)

project(GITES_TRANSFER LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt6 REQUIRED COMPONENTS Widgets Network)

add_executable(GITES_TRANSFER main.cpp)

target_include_directories(GITES_TRANSFER PRIVATE
    /usr/include/x86_64-linux-gnu/qt6/QtNetwork
)

target_link_libraries(GITES_TRANSFER PRIVATE
    Qt6::Widgets
    Qt6::Network
)