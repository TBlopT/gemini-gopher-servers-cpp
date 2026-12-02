cmake_minimum_required(VERSION 3.13)
project(protocol_server LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Threads REQUIRED)
find_package(OpenSSL REQUIRED)

add_executable(protocol_server
    protocol_server.cpp
    ProtocolServer.cpp
    GopherServer.cpp
    GopherConnection.cpp
    GeminiServer.cpp
    GeminiConnection.cpp
)

target_link_libraries(protocol_server PRIVATE Threads::Threads OpenSSL::SSL OpenSSL::Crypto)
