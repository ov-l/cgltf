
cmake_minimum_required(VERSION 3.16)
project(cgltf VERSION 1.15)

add_library(cgltf INTERFACE)

include(GNUInstallDirs)
target_include_directories(cgltf INTERFACE
  $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)

install(TARGETS cgltf
  EXPORT cgltf-targets)

install(EXPORT cgltf-targets
  FILE cgltf-targets.cmake
  NAMESPACE cgltf::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/cgltf)
  
# Create a config file for the package
include(CMakePackageConfigHelpers)
configure_package_config_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/cgltf-config.cmake.in"
  "${CMAKE_CURRENT_BINARY_DIR}/cgltf-config.cmake"
  INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/cgltf)

install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/cgltf-config.cmake"
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/cgltf)

install(
    DIRECTORY       ${CMAKE_CURRENT_SOURCE_DIR}
    DESTINATION     ${CMAKE_INSTALL_INCLUDEDIR}
    FILES_MATCHING  PATTERN "*.h"
)

include(CPack)
