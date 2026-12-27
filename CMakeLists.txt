cmake_minimum_required(VERSION 3.20)
project(MyApp LANGUAGES CXX)

# Use C++20 globally
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Define your executable and list its .cpp files
add_executable(my_parser
    src/main.cpp
)

# Turn on helpful compiler warnings
target_compile_options(my_parser PRIVATE -Wall -Wextra -Wpedantic)