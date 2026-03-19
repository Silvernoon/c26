set(extern_MODULES cpptrace.cppm)

add_library(extern)

target_sources(extern
  PUBLIC
    FILE_SET CXX_MODULES FILES
        ${extern_MODULES}
)

target_link_libraries(extern cpptrace::cpptrace)
