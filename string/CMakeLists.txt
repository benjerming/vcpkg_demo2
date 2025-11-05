cmake_minimum_required(VERSION 3.20)

add_executable(string string.cpp)
target_compile_features(string PRIVATE cxx_std_23)
