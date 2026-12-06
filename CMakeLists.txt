cmake_minimum_required(VERSION 3.16)
project(system-monitor)

add_executable(sysmon main.c)

# set variable for the C preprocessor to detect the operatong system
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  target_link_libraries(sysmon ncurses)
endif()
if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  target_link_libraries(sysmon ncurses "-framework IOKit")
endif()
if(CMAKE_SYSTEM_NAME STREQUAL "Windows")
  target_link_libraries(sysmon ncurses)
endif()

target_sources(sysmon
  PRIVATE
    main.c
)