cmake_minimum_required(VERSION 3.5)
project(uha_imu_zoe_can_msgs)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(std_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/StatusWord.msg"
  "msg/DeltaV.msg"
  "msg/DeltaQ.msg"
  "msg/Utc.msg"
  "msg/EulerAngles.msg"
  "msg/LatLon.msg"
  "msg/GnssReceiverStatus.msg"
  "msg/GnssReceiverDop.msg"
  
  DEPENDENCIES geometry_msgs std_msgs
)

ament_package()
