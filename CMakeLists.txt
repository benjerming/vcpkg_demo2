cmake_minimum_required(VERSION 3.20)

project(HelloWorld)

find_package(fmt CONFIG REQUIRED)
find_package(boost-asio CONFIG REQUIRED)

add_executable(HelloWorld helloworld.cpp)
target_link_libraries(HelloWorld PRIVATE fmt::fmt boost-asio::boost-asio)

add_subdirectory(string)
