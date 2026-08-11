file(GLOB dom_files ${CMAKE_CURRENT_SOURCE_DIR}/dom/*.cpp)
if( CMAKE_SYSTEM_NAME STREQUAL "WindowsStore" )
  # uwp folds this schema into the main library
  add_library(colladadom150 OBJECT ${dom_files})
else()
  add_library(colladadom150 STATIC ${dom_files})
endif()
set_target_properties(colladadom150 PROPERTIES COMPILE_FLAGS "${COLLADA_COMPILE_FLAGS}" LINK_FLAGS "${libpcrecpp_LDFLAGS_OTHERS}")
