cmake_minimum_required(VERSION 3.5)
project( IntroToCV VERSION 1.0.0)
find_package( OpenCV REQUIRED )

#message(STATUS "OpenCV_INCLUDE_DIRS = ${OpenCV_INCLUDE_DIRS}")
#message(STATUS "OpenCV_LIBS = ${OpenCV_LIBS}")

include_directories( ${OpenCV_INCLUDE_DIRS} )

# Rotate and dislay
add_executable( IntroToCV IntroToCV.cpp )
target_link_libraries( IntroToCV ${OpenCV_LIBS} )

# Display the image
#add_executable( DisplayImage DisplayImage.cpp )
#target_link_libraries( DisplayImage ${OpenCV_LIBS} )

set(CPACK_PROJECT_NAME ${PROJECT_NAME})
set(CPACK_PROJECT_VERSION ${PROJECT_VERSION})