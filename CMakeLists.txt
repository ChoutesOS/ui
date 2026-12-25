# org.choutes.ui: the Choutes building blocks for QML (Tokens and the
# primitives), plus a small C++ plugin for what QML cannot do itself
# (blur behind a window). Installed with the choutes-ui package.
#
# The QML files are copied into build/qml/org/choutes/ui and the plugin is
# built into build/qml/org/choutes/ui/effects, so the tests (and anyone with
# QML_IMPORT_PATH=build/qml) use the module exactly as it is installed.
# The plugin is a module of its own (org.choutes.ui.effects): the QML part of
# org.choutes.ui also loads straight from the source tree, where no plugin
# is built (the shell's load tests do that); only MicaWindow needs it.

cmake_minimum_required(VERSION 3.22)
project(choutes-ui LANGUAGES CXX)

set(QT_MIN_VERSION 6.6)
set(KF_MIN_VERSION 6.0)

find_package(ECM ${KF_MIN_VERSION} REQUIRED NO_MODULE)
set(CMAKE_MODULE_PATH ${ECM_MODULE_PATH})

include(KDEInstallDirs)
include(KDECMakeSettings)
include(KDECompilerSettings NO_POLICY_SCOPE)
include(FeatureSummary)

find_package(Qt6 ${QT_MIN_VERSION} REQUIRED COMPONENTS Core Gui Qml Quick)
find_package(KF6 ${KF_MIN_VERSION} REQUIRED COMPONENTS Config WindowSystem)

set(CHOUTES_UI_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/org/choutes/ui")
set(CHOUTES_UI_BUILD_DIR "${CMAKE_BINARY_DIR}/qml/org/choutes/ui")
set(CHOUTES_UI_EFFECTS_BUILD_DIR "${CHOUTES_UI_BUILD_DIR}/effects")

# The module's files: qmldir and every QML file, nothing else (no C++
# sources, no tests). Sorted so the order never depends on the disk.
file(GLOB _choutes_ui_qml CONFIGURE_DEPENDS LIST_DIRECTORIES false
    RELATIVE "${CHOUTES_UI_SOURCE_DIR}" "${CHOUTES_UI_SOURCE_DIR}/*.qml")
list(SORT _choutes_ui_qml)
set(CHOUTES_UI_FILES qmldir ${_choutes_ui_qml})
foreach(_f IN LISTS CHOUTES_UI_FILES)
    configure_file("${CHOUTES_UI_SOURCE_DIR}/${_f}" "${CHOUTES_UI_BUILD_DIR}/${_f}" COPYONLY)
endforeach()

add_library(choutesuiplugin MODULE
    org/choutes/ui/plugin/choutesuiplugin.cpp
    org/choutes/ui/plugin/lookreader.cpp
    org/choutes/ui/plugin/lookreader.h
    org/choutes/ui/plugin/windoweffects.cpp
    org/choutes/ui/plugin/windoweffects.h)
set_target_properties(choutesuiplugin PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY "${CHOUTES_UI_EFFECTS_BUILD_DIR}"
    PREFIX "lib")
file(WRITE "${CHOUTES_UI_EFFECTS_BUILD_DIR}/qmldir"
    "module org.choutes.ui.effects\nplugin choutesuiplugin\n")
target_link_libraries(choutesuiplugin PRIVATE
    Qt6::Core Qt6::Gui Qt6::Qml Qt6::Quick
    KF6::ConfigCore KF6::WindowSystem)

set(CHOUTES_UI_INSTALL_DIR "${KDE_INSTALL_QMLDIR}/org/choutes/ui")
install(TARGETS choutesuiplugin DESTINATION "${CHOUTES_UI_INSTALL_DIR}/effects")
install(FILES "${CHOUTES_UI_EFFECTS_BUILD_DIR}/qmldir" DESTINATION "${CHOUTES_UI_INSTALL_DIR}/effects")
foreach(_f IN LISTS CHOUTES_UI_FILES)
    install(FILES "${CHOUTES_UI_SOURCE_DIR}/${_f}" DESTINATION "${CHOUTES_UI_INSTALL_DIR}")
endforeach()

if(BUILD_TESTING)
    find_program(QMLTESTRUNNER qmltestrunner
        HINTS "${QT6_INSTALL_PREFIX}/${QT6_INSTALL_BINS}" /usr/lib/qt6/bin REQUIRED)
    set(_choutes_ui_test_env
        QT_QPA_PLATFORM=offscreen
        QT_QUICK_BACKEND=software
        # no Plasma colours: Tokens paints Choutes Night, as on a login screen
        QT_QPA_PLATFORMTHEME=
        LANG=en_US.UTF-8
        XDG_CONFIG_HOME=${CMAKE_BINARY_DIR}/test-config)
    set(_choutes_ui_tests "${CMAKE_CURRENT_SOURCE_DIR}/tests/qml")

    # the module as installed, with its plugin
    add_test(NAME choutes-ui
        COMMAND ${QMLTESTRUNNER} -input "${_choutes_ui_tests}" -import "${CMAKE_BINARY_DIR}/qml")
    set_tests_properties(choutes-ui PROPERTIES
        ENVIRONMENT "${_choutes_ui_test_env}"
        # the plugin must load here: a skip for it is a failure
        FAIL_REGULAR_EXPRESSION "plugin not loaded")

    # straight from the source tree, without the plugin: what the shell's
    # load tests do. Everything but MicaWindow must still work.
    add_test(NAME choutes-ui-source
        COMMAND ${QMLTESTRUNNER} -input "${_choutes_ui_tests}" -import "${CMAKE_CURRENT_SOURCE_DIR}")
    set_tests_properties(choutes-ui-source PROPERTIES ENVIRONMENT "${_choutes_ui_test_env}")

    # the look follows choutesshellrc [Appearance] Look through the plugin
    set(_choutes_ui_look_env ${_choutes_ui_test_env})
    list(FILTER _choutes_ui_look_env EXCLUDE REGEX "^XDG_CONFIG_HOME=")
    list(APPEND _choutes_ui_look_env
        XDG_CONFIG_HOME=${CMAKE_CURRENT_SOURCE_DIR}/tests/qml-look/config)
    add_test(NAME choutes-ui-look
        COMMAND ${QMLTESTRUNNER} -input "${CMAKE_CURRENT_SOURCE_DIR}/tests/qml-look"
                -import "${CMAKE_BINARY_DIR}/qml")
    set_tests_properties(choutes-ui-look PROPERTIES
        ENVIRONMENT "${_choutes_ui_look_env}"
        FAIL_REGULAR_EXPRESSION "plugin not loaded")
endif()

feature_summary(WHAT ALL INCLUDE_QUIET_PACKAGES FATAL_ON_MISSING_REQUIRED_PACKAGES)
