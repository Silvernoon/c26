add_executable(app main.cpp)

target_link_libraries(app PRIVATE extern)

target_sources(app
  PUBLIC
    FILE_SET CXX_MODULES FILES
      functions.cppm
)
