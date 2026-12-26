cmake_minimum_required(VERSION 3.6)

project(client_app)

find_package(libappimage REQUIRED)

add_executable(client_app main.c)
target_link_libraries(client_app libappimage)
