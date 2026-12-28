cmake_minimum_required(VERSION 3.16)
project(qttasktree-examples LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)

find_package(Qt6 6.11 REQUIRED COMPONENTS Core TaskTree)

find_package(Qt6 QUIET COMPONENTS Widgets)
if(Qt6Widgets_FOUND)
    add_subdirectory(moveblocks)
else()
    message(WARNING "Qt6::Widgets not found - skipping Widgets-based examples")
endif()

find_package(Qt6 QUIET COMPONENTS Quick)
if(Qt6Quick_FOUND)
    #add_subdirectory(automotive-infotainment)
else()
    message(WARNING "Qt6::Quick not found - skipping QML-based examples")
endif()
