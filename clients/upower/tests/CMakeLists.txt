find_package(GTest REQUIRED)
include(GoogleTest)

add_executable(upower-client-tests upower_test.cpp)
target_link_libraries(upower-client-tests PRIVATE Cutefish::UPowerClient GTest::gtest_main)
# Isolate mock services from the host desktop.
find_program(DBUS_RUN_SESSION dbus-run-session REQUIRED)

if(CMAKE_VERSION VERSION_GREATER_EQUAL "3.29")
    set_property(TARGET upower-client-tests PROPERTY
        TEST_LAUNCHER "${DBUS_RUN_SESSION};--")
    gtest_discover_tests(upower-client-tests PROPERTIES TIMEOUT 60)
else()
    add_test(NAME upower-client-tests
        COMMAND ${DBUS_RUN_SESSION} -- $<TARGET_FILE:upower-client-tests>)
    set_tests_properties(upower-client-tests PROPERTIES TIMEOUT 120)
endif()
