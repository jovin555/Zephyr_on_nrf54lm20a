cmake_minimum_required(VERSION 3.13.1)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(day12_CBOR_over_USB)

target_sources(app PRIVATE src/main.c)
