find_package(orocos_kdl REQUIRED)

if(NOT TARGET orocos_kdl::orocos_kdl)
  add_library(orocos_kdl::orocos_kdl INTERFACE IMPORTED)
  set_target_properties(orocos_kdl::orocos_kdl PROPERTIES
    INTERFACE_INCLUDE_DIRECTORIES "${orocos_kdl_INCLUDE_DIRS}"
    INTERFACE_LINK_LIBRARIES "${orocos_kdl_LIBRARIES}")
endif()

add_library(moveit_dynamics_solver SHARED src/dynamics_solver.cpp)
target_include_directories(
  moveit_dynamics_solver
  PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
         $<INSTALL_INTERFACE:include/moveit_core>)
set_target_properties(moveit_dynamics_solver
                      PROPERTIES VERSION "${${PROJECT_NAME}_VERSION}")

target_link_libraries(moveit_dynamics_solver
  PUBLIC
    urdf::urdf
    urdfdom_headers::urdfdom_headers
    orocos_kdl::orocos_kdl
    visualization_msgs::visualization_msgs__rosidl_generator_cpp
    visualization_msgs::visualization_msgs__rosidl_typesupport_cpp
    kdl_parser::kdl_parser
    moveit_robot_state
    moveit_utils)

install(DIRECTORY include/ DESTINATION include/moveit_core)
