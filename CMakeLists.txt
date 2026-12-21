cmake_minimum_required(VERSION 3.7)
project(Filters)

include(filters.cmake)

add_definitions(-fpic)

set(CMAKE_BUILD_TYPE Release)

SET(DASHIN_SRC
        ${CMAKE_CURRENT_SOURCE_DIR}/dmx_dash.c
        ${CMAKE_CURRENT_SOURCE_DIR}/dash_client.c
        ${CMAKE_CURRENT_SOURCE_DIR}/mpd.c
        ${CMAKE_CURRENT_SOURCE_DIR}/m3u8.c
)

SET(DASHIN_INC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

add_filter(dashin
        "${DASHIN_SRC}"
        ""
        []
        ""
        "${DASHIN_INC}"
        ""
        "1")
