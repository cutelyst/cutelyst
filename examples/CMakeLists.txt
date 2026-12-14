add_subdirectory(hello-world)
# Qt Widgets still pulls the removed AGL framework on current Apple SDKs.
if(NOT APPLE)
    add_subdirectory(embedded-widgets)
endif()
