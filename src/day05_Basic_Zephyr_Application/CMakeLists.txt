cmake_minimum_required(VERSION 3.13.1)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(day05_Basic_Zephyr_Application)

target_sources(app PRIVATE src/main.c)
