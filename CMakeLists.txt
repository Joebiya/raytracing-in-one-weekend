cmake_minimum_required(VERSION 4.0)
project(InOneWeekend)

set(CMAKE_CXX_STANDARD 14)

include_directories(.)

add_executable(InOneWeekend
        camera.h
        color.h
        hittable.h
        hittable_list.h
        interval.h
        main.cc
        material.h
        ray.h
        rtweekend.h
        sphere.h
        vec3.h)
