cmake_minimum_required(VERSION 3.13.1)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(day24_Power_Management_Sleep)

target_sources(app PRIVATE src/main.c)
