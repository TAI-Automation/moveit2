add_library(moveit_planning_interface SHARED src/planning_interface.cpp
                                             src/planning_response.cpp)
target_include_directories(
  moveit_planning_interface
  PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
         $<INSTALL_INTERFACE:include/moveit_core>)
set_target_properties(moveit_planning_interface
                      PROPERTIES VERSION "${${PROJECT_NAME}_VERSION}")
target_link_libraries(moveit_planning_interface
  PUBLIC
    moveit_msgs::moveit_msgs__rosidl_generator_cpp
    moveit_msgs::moveit_msgs__rosidl_typesupport_cpp
    urdf::urdf
    urdfdom::urdfdom
    urdfdom_headers::urdfdom_headers
    moveit_robot_trajectory
    moveit_robot_state
    moveit_planning_scene
    moveit_utils)

install(DIRECTORY include/ DESTINATION include/moveit_core)
