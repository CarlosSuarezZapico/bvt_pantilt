cmake_minimum_required(VERSION 3.0.2)
project(bvt_pantilt)

find_package(catkin REQUIRED COMPONENTS
  message_generation
  rospy
  sensor_msgs
  std_msgs
)

add_message_files(
  FILES
  PanTiltOrientation.msg
)

generate_messages(
  DEPENDENCIES
  std_msgs
)

catkin_package(
  CATKIN_DEPENDS
    message_runtime
    rospy
    sensor_msgs
    std_msgs
)

catkin_install_python(PROGRAMS
  src/node_pantilt.py
  src/node_pantilt_sim.py
  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)

install(FILES
  src/driver_pantilt.py
  DESTINATION ${CATKIN_PACKAGE_PYTHON_DESTINATION}
)

install(PROGRAMS
  scripts/wiggler_pan.sh
  scripts/wiggler_tilt.sh
  scripts/wiggler_tilt_45.sh
  scripts/wiggler_tilt_90.sh
  DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
)

install(DIRECTORY
  launch
  msg
  DESTINATION ${CATKIN_PACKAGE_SHARE_DESTINATION}
)
