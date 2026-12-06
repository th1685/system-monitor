cmake_minimum_required(VERSION 3.16)
project(system-monitor)

add_executable(sysmon main.c)
target_link_libraries(sysmon ncurses "-framework IOKit")

target_sources(sysmon
  PRIVATE
    main.c
)