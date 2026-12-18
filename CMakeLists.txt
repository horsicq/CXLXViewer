# Copyright (c) 2026 hors<horsicq@gmail.com>. SPDX-License-Identifier: MIT
cmake_minimum_required(VERSION 3.21)
# release_version.txt is shared by the programs and packaging scripts.
file(READ "${CMAKE_CURRENT_LIST_DIR}/release_version.txt" _cxpkg_release_version)
# Match the entire raw file before trimming, so scripts reading its first line
# see the same version. Components use canonical decimal spelling.
if(NOT "${_cxpkg_release_version}" MATCHES "^(0|[1-9][0-9]*)\\.(0|[1-9][0-9]*)\\.(0|[1-9][0-9]*)(\r?\n)?$")
    message(FATAL_ERROR "release_version.txt must contain only MAJOR.MINOR.PATCH with an optional final newline and no leading zeros")
endif()
string(STRIP "${_cxpkg_release_version}" _cxpkg_release_version)

project(CXLXViewer VERSION ${_cxpkg_release_version} DESCRIPTION "LX (Linear Executable) viewer: console, terminal and native GUI" LANGUAGES C)

include(CTest)
include(GNUInstallDirs)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")

option(CXLXVIEWER_BUILD_CONSOLE "Build the console viewer" ON)
option(CXLXVIEWER_BUILD_TUI "Build the terminal viewer" ON)
option(CXLXVIEWER_BUILD_GUI "Build the native desktop viewer" ON)
if(NOT CXLXVIEWER_BUILD_CONSOLE AND NOT CXLXVIEWER_BUILD_TUI AND NOT CXLXVIEWER_BUILD_GUI)
    message(FATAL_ERROR "Enable at least one CXLXViewer frontend")
endif()

set(_cxlx_dependencies "${CMAKE_CURRENT_SOURCE_DIR}/../_mylibs")
if(IS_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/dep")
    set(_cxlx_dependencies "${CMAKE_CURRENT_SOURCE_DIR}/dep")
endif()
set(XXFORMATVIEWER_SOURCE_DIR "${_cxlx_dependencies}/xxformatviewer" CACHE PATH "xxformatviewer checkout")

# xxformatviewer brings xxfclib (with cdisasm), xxdatastructs, xxdemangle and,
# for the TUI/GUI, xxwidgets from the sibling checkouts.
if(NOT TARGET xxformatviewer::xxformatviewer)
    function(cxlxviewer_add_formatviewer)
        set(XXFORMATVIEWER_BUILD_UI OFF)
        if(CXLXVIEWER_BUILD_TUI OR CXLXVIEWER_BUILD_GUI)
            set(XXFORMATVIEWER_BUILD_UI ON)
        endif()
        set(XXFORMATVIEWER_BUILD_TESTS ${BUILD_TESTING})
        foreach(_lib xxfclib xxdatastructs xxdemangle cdisasm xxwidgets)
            string(TOUPPER ${_lib} _upper)
            if(NOT DEFINED XXFORMATVIEWER_${_upper}_DIR)
                set(XXFORMATVIEWER_${_upper}_DIR "${_cxlx_dependencies}/${_lib}")
            endif()
        endforeach()
        if(XXFORMATVIEWER_BUILD_UI AND NOT CXLXVIEWER_BUILD_GUI)
            # TUI only: no native backend (its CMake 3.20 cache semantics can remove a normal binding).
            if(DEFINED CACHE{XXWIDGETS_NATIVE_BACKEND})
                set(_saved_backend "$CACHE{XXWIDGETS_NATIVE_BACKEND}")
                set(_had_backend ON)
            endif()
            set(XXWIDGETS_NATIVE_BACKEND none CACHE STRING "Native xxwidgets backend" FORCE)
        elseif(CXLXVIEWER_BUILD_GUI AND XXWIDGETS_NATIVE_BACKEND STREQUAL "none")
            message(FATAL_ERROR "CXLXVIEWER_BUILD_GUI needs a native xxwidgets backend")
        endif()
        add_subdirectory("${XXFORMATVIEWER_SOURCE_DIR}" "${CMAKE_BINARY_DIR}/deps/xxformatviewer")
        if(XXFORMATVIEWER_BUILD_UI AND NOT CXLXVIEWER_BUILD_GUI)
            if(_had_backend)
                set(XXWIDGETS_NATIVE_BACKEND "${_saved_backend}" CACHE STRING "Native xxwidgets backend" FORCE)
            else()
                unset(XXWIDGETS_NATIVE_BACKEND CACHE)
            endif()
        endif()
    endfunction()
    cxlxviewer_add_formatviewer()
endif()

function(cxlxviewer_configure target)
    target_compile_features(${target} PRIVATE c_std_11)
    target_compile_definitions(${target} PRIVATE CXLXVIEWER_VERSION="${PROJECT_VERSION}")
    if(MSVC)
        target_compile_options(${target} PRIVATE /W4 /utf-8)
        target_compile_definitions(${target} PRIVATE _CRT_SECURE_NO_WARNINGS)
    else()
        target_compile_options(${target} PRIVATE -Wall -Wextra -Wpedantic)
        target_compile_definitions(${target} PRIVATE _FILE_OFFSET_BITS=64)
    endif()
endfunction()

add_library(cxlxviewer_app STATIC src/app.c src/app.h)
target_include_directories(cxlxviewer_app PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/src")
target_link_libraries(cxlxviewer_app PUBLIC xxformatviewer::xxformatviewer)
cxlxviewer_configure(cxlxviewer_app)

set(_cxlx_frontends)
if(CXLXVIEWER_BUILD_CONSOLE)
    add_executable(CXLXViewer src/cli.c)
    set_target_properties(CXLXViewer PROPERTIES OUTPUT_NAME cxlxviewer)
    target_link_libraries(CXLXViewer PRIVATE cxlxviewer_app)
    cxlxviewer_configure(CXLXViewer)
    list(APPEND _cxlx_frontends CXLXViewer)
endif()
if(CXLXVIEWER_BUILD_TUI)
    add_executable(CXLXViewerTUI src/tui.c)
    set_target_properties(CXLXViewerTUI PROPERTIES OUTPUT_NAME cxlxviewer-tui)
    target_link_libraries(CXLXViewerTUI PRIVATE cxlxviewer_app xxformatviewer::xxformatviewer_ui)
    cxlxviewer_configure(CXLXViewerTUI)
    list(APPEND _cxlx_frontends CXLXViewerTUI)
endif()
if(CXLXVIEWER_BUILD_GUI)
    add_executable(CXLXViewerGUI WIN32 MACOSX_BUNDLE src/gui.c)
    set_target_properties(CXLXViewerGUI PROPERTIES
        OUTPUT_NAME cxlxviewer-gui
        MACOSX_BUNDLE_BUNDLE_NAME CXLXViewer
        MACOSX_BUNDLE_GUI_IDENTIFIER org.horsicq.CXLXViewer
        MACOSX_BUNDLE_SHORT_VERSION_STRING "${PROJECT_VERSION}")
    target_link_libraries(CXLXViewerGUI PRIVATE cxlxviewer_app xxformatviewer::xxformatviewer_ui)
    if(WIN32 AND NOT MSVC)
        target_link_options(CXLXViewerGUI PRIVATE -municode) # wWinMain
    endif()
    cxlxviewer_configure(CXLXViewerGUI)
    list(APPEND _cxlx_frontends CXLXViewerGUI)
endif()

include(packaging/icons.cmake)

install(TARGETS ${_cxlx_frontends}
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
    BUNDLE DESTINATION .)
install(FILES README.md LICENSE DESTINATION "${CMAKE_INSTALL_DATADIR}/doc/CXLXViewer")
foreach(_lib xxformatviewer xxfclib xxdatastructs xxdemangle cdisasm xxwidgets)
    string(TOUPPER "${_lib}" _upper)
    if(_lib STREQUAL "xxformatviewer")
        set(_cxpkg_license_dir "${XXFORMATVIEWER_SOURCE_DIR}")
    elseif(DEFINED XXFORMATVIEWER_${_upper}_DIR)
        set(_cxpkg_license_dir "${XXFORMATVIEWER_${_upper}_DIR}")
    else()
        set(_cxpkg_license_dir "${_cxlx_dependencies}/${_lib}")
    endif()
    if(EXISTS "${_cxpkg_license_dir}/LICENSE")
        install(FILES "${_cxpkg_license_dir}/LICENSE"
            DESTINATION "${CMAKE_INSTALL_DATADIR}/CXLXViewer/licenses" RENAME ${_lib}-LICENSE)
    endif()
endforeach()
unset(_cxpkg_license_dir)

if(BUILD_TESTING AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/private_tests/test_core.c")
    # Real LX corpus files only; damaged variants are written by the tests.
    set(CXLXVIEWER_TEST_FILES
        "F:/out_iso/out_tmp2/LX/Operation system/OS_2[80386, 32-bit, EXE]/15df1f8cb2c5b14770340e4a86bb99ef_GMIDI.MSD"
        "F:/out_iso/out_tmp2/LX/Operation system/OS_2[80386, 32-bit, EXE]/bb7e5c1ec0536bbc4123527fd5d44e9a_WALLDLL.DLL"
        "F:/out_iso/out_tmp2/LX/Operation system/OS_2[80386, 32-bit, EXE]/23263fc9df0f80dbcc212f5b3e4277c2_GAMEVDD.SYS"
        "F:/out_iso/out_tmp2/LX/Operation system/OS_2[80386, 32-bit, EXE]/3f4e43471acfd4c897ccdd2bb7da91c2_CALCS.DLL"
        "F:/out_iso/out_tmp2/LX/Operation system/OS_2[80386, 32-bit, EXE]/5fd9e40815bc3f7bff606a30354fb288_SHIPS.DLL"
        CACHE STRING "Real LX corpus files")
    set(CXLXVIEWER_PYTHON "C:/Python313/python.exe" CACHE FILEPATH "Python for the console and GUI test scripts")
    if(NOT EXISTS "${CXLXVIEWER_PYTHON}")
        find_package(Python3 COMPONENTS Interpreter QUIET)
        if(Python3_Interpreter_FOUND)
            set(CXLXVIEWER_PYTHON "${Python3_EXECUTABLE}" CACHE FILEPATH "" FORCE)
        endif()
    endif()
    set(_cxlx_work "${CMAKE_BINARY_DIR}/tests")
    file(MAKE_DIRECTORY "${_cxlx_work}" "${_cxlx_work}/core")
    add_executable(cxlxviewer_core_tests private_tests/test_core.c)
    target_link_libraries(cxlxviewer_core_tests PRIVATE cxlxviewer_app)
    cxlxviewer_configure(cxlxviewer_core_tests)
    add_test(NAME cxlxviewer.core COMMAND cxlxviewer_core_tests "${_cxlx_work}/core" ${CXLXVIEWER_TEST_FILES})
    set_tests_properties(cxlxviewer.core PROPERTIES TIMEOUT 900)
    if(CXLXVIEWER_BUILD_CONSOLE)
        add_test(NAME cxlxviewer.help COMMAND CXLXViewer --help)
        set_tests_properties(cxlxviewer.help PROPERTIES PASS_REGULAR_EXPRESSION "Usage: cxlxviewer")
        add_test(NAME cxlxviewer.version COMMAND CXLXViewer --version)
        set_tests_properties(cxlxviewer.version PROPERTIES PASS_REGULAR_EXPRESSION "CXLXViewer ${PROJECT_VERSION}")
        add_test(NAME cxlxviewer.usage COMMAND CXLXViewer --no-such-option)
        set_tests_properties(cxlxviewer.usage PROPERTIES WILL_FAIL ON)
        if(EXISTS "${CXLXVIEWER_PYTHON}")
            add_test(NAME cxlxviewer.cli COMMAND "${CXLXVIEWER_PYTHON}" -I -B "${CMAKE_CURRENT_SOURCE_DIR}/private_tests/cli.py"
                "$<TARGET_FILE:CXLXViewer>" "${_cxlx_work}/cli" ${CXLXVIEWER_TEST_FILES})
            set_tests_properties(cxlxviewer.cli PROPERTIES TIMEOUT 900)
            # Markdown tables of every page (--all) against --all --json / --list --json,
            # exit codes, truncated and damaged copies.
            add_test(NAME cxlxviewer.tables COMMAND "${CXLXVIEWER_PYTHON}" -I -B "${CMAKE_CURRENT_SOURCE_DIR}/private_tests/tables.py"
                "$<TARGET_FILE:CXLXViewer>" "${_cxlx_work}/tables" ${CXLXVIEWER_TEST_FILES})
            set_tests_properties(cxlxviewer.tables PROPERTIES TIMEOUT 1800)
        endif()
    endif()
    if(CXLXVIEWER_BUILD_TUI)
        add_test(NAME cxlxviewer.tui.version COMMAND CXLXViewerTUI --version)
        set_tests_properties(cxlxviewer.tui.version PROPERTIES PASS_REGULAR_EXPRESSION "cxlxviewer-tui ${PROJECT_VERSION}")
    endif()
    # The GUI and TUI share the headless --smoke-test page walker.
    if(CXLXVIEWER_BUILD_GUI AND (APPLE OR WIN32 OR DEFINED ENV{DISPLAY}) AND EXISTS "${CXLXVIEWER_PYTHON}")
        add_test(NAME cxlxviewer.gui COMMAND "${CXLXVIEWER_PYTHON}" -I -B "${CMAKE_CURRENT_SOURCE_DIR}/private_tests/gui.py"
            "$<TARGET_FILE:CXLXViewerGUI>" "${_cxlx_work}/gui" ${CXLXVIEWER_TEST_FILES})
        set_tests_properties(cxlxviewer.gui PROPERTIES TIMEOUT 1200)
    endif()
    if(CXLXVIEWER_BUILD_TUI AND EXISTS "${CXLXVIEWER_PYTHON}")
        add_test(NAME cxlxviewer.tui.smoke COMMAND "${CXLXVIEWER_PYTHON}" -I -B "${CMAKE_CURRENT_SOURCE_DIR}/private_tests/gui.py"
            "$<TARGET_FILE:CXLXViewerTUI>" "${CMAKE_BINARY_DIR}/tests/tui" ${CXLXVIEWER_TEST_FILES})
        set_tests_properties(cxlxviewer.tui.smoke PROPERTIES TIMEOUT 1200)
    endif()
endif()

if(DEFINED XXFORMATVIEWER_XXFCLIB_DIR)
    set(_cxpkg_xxfclib_dir "${XXFORMATVIEWER_XXFCLIB_DIR}")
else()
    set(_cxpkg_xxfclib_dir "${_cxlx_dependencies}/xxfclib")
endif()
# Embedded format support retains these upstream notices.
foreach(_cxpkg_notice IN ITEMS LICENSE.UNICODE LICENSE.YARA-X)
    if(EXISTS "${_cxpkg_xxfclib_dir}/${_cxpkg_notice}")
        install(FILES "${_cxpkg_xxfclib_dir}/${_cxpkg_notice}"
            DESTINATION "${CMAKE_INSTALL_DATADIR}/CXLXViewer/licenses/xxfclib")
    endif()
endforeach()
foreach(_cxpkg_notice IN ITEMS
    src/algo/bzip2/LICENSE.bzip2
    src/algo/wavpack/LICENSE
    src/algo/packmp3/COPYING
    src/algo/packmp3/COPYING.LESSER
    src/algo/packmp3/PROVENANCE.md
    src/formats/archive/xpk_compressed_file/LICENSE.ancient
    src/die_engine/audio_db/LICENSE.DIE
    src/formats/filesystem/hfsplus/LICENSE.NetBSD
    src/formats/filesystem/hfsplus/LICENSE.Unicode
    src/formats/archive/cab/xx_cab_cp932.LICENSE
    src/formats/installer/fead/ZLIB_LICENSE.txt)
    if(EXISTS "${_cxpkg_xxfclib_dir}/${_cxpkg_notice}")
        get_filename_component(_cxpkg_notice_subdir "${_cxpkg_notice}" DIRECTORY)
        install(FILES "${_cxpkg_xxfclib_dir}/${_cxpkg_notice}"
            DESTINATION "${CMAKE_INSTALL_DATADIR}/CXLXViewer/licenses/xxfclib/${_cxpkg_notice_subdir}")
    endif()
endforeach()
if(DEFINED XXFORMATVIEWER_CDISASM_DIR)
    set(_cxpkg_cdisasm_dir "${XXFORMATVIEWER_CDISASM_DIR}")
else()
    set(_cxpkg_cdisasm_dir "${_cxlx_dependencies}/cdisasm")
endif()
foreach(_cxpkg_notice IN ITEMS LICENSE THIRD_PARTY_NOTICES.md)
    if(EXISTS "${_cxpkg_cdisasm_dir}/${_cxpkg_notice}")
        install(FILES "${_cxpkg_cdisasm_dir}/${_cxpkg_notice}"
            DESTINATION "${CMAKE_INSTALL_DATADIR}/CXLXViewer/licenses/cdisasm")
    endif()
endforeach()
if(IS_DIRECTORY "${_cxpkg_cdisasm_dir}/LICENSES")
    install(DIRECTORY "${_cxpkg_cdisasm_dir}/LICENSES/"
        DESTINATION "${CMAKE_INSTALL_DATADIR}/CXLXViewer/licenses/cdisasm/LICENSES"
        FILES_MATCHING PATTERN "*.txt")
endif()
unset(_cxpkg_cdisasm_dir)
unset(_cxpkg_xxfclib_dir)
unset(_cxpkg_notice)
unset(_cxpkg_notice_subdir)

# Bundle the MSVC release runtime with portable Windows packages.
if(MSVC)
    set(CMAKE_INSTALL_SYSTEM_RUNTIME_DESTINATION "${CMAKE_INSTALL_BINDIR}")
    set(CMAKE_INSTALL_UCRT_LIBRARIES TRUE)
    include(InstallRequiredSystemLibraries)
endif()

# ---- Packaging (CPack) ------------------------------------------------------
# Windows: portable ZIP. Linux: TGZ, DEB and (with rpmbuild) RPM. macOS:
# DragNDrop disk image and TGZ. The scripts in packaging/<OS> drive these.
string(TOLOWER "${CMAKE_SYSTEM_PROCESSOR}" _cxpkg_processor)
if(WIN32)
    if(CMAKE_GENERATOR_PLATFORM)
        string(TOLOWER "${CMAKE_GENERATOR_PLATFORM}" _cxpkg_arch)
    elseif(CMAKE_C_COMPILER_ARCHITECTURE_ID MATCHES "^[Aa][Rr][Mm]64$")
        set(_cxpkg_arch "arm64")
    elseif(CMAKE_C_COMPILER_ARCHITECTURE_ID MATCHES "^[Xx]64$")
        set(_cxpkg_arch "x64")
    elseif(CMAKE_C_COMPILER_ARCHITECTURE_ID MATCHES "^[Xx]86$")
        set(_cxpkg_arch "win32")
    elseif(_cxpkg_processor MATCHES "arm64|aarch64")
        set(_cxpkg_arch "arm64")
    elseif(CMAKE_SIZEOF_VOID_P EQUAL 8)
        set(_cxpkg_arch "x64")
    else()
        set(_cxpkg_arch "win32")
    endif()
    if(_cxpkg_arch STREQUAL "x64")
        set(_cxpkg_package_suffix "win64")
    elseif(_cxpkg_arch STREQUAL "arm64")
        set(_cxpkg_package_suffix "winarm64")
    else()
        set(_cxpkg_package_suffix "win32")
    endif()
    set(CPACK_GENERATOR "ZIP")
    set(CPACK_PACKAGE_FILE_NAME
        "cxlxviewer_${_cxpkg_package_suffix}_portable_${PROJECT_VERSION}")
    unset(_cxpkg_arch)
    unset(_cxpkg_package_suffix)
elseif(APPLE)
    if("arm64" IN_LIST CMAKE_OSX_ARCHITECTURES AND "x86_64" IN_LIST CMAKE_OSX_ARCHITECTURES)
        set(_cxpkg_processor "universal2")
    elseif(CMAKE_OSX_ARCHITECTURES)
        string(JOIN "-" _cxpkg_processor ${CMAKE_OSX_ARCHITECTURES})
    endif()
    set(CPACK_GENERATOR "DragNDrop;TGZ")
    set(CPACK_PACKAGE_FILE_NAME
        "cxlxviewer_macos_${_cxpkg_processor}_${PROJECT_VERSION}")
    set(CPACK_DMG_VOLUME_NAME "CXLXViewer ${PROJECT_VERSION}")
else()
    set(CPACK_GENERATOR "TGZ;DEB")
    find_program(_cxpkg_rpmbuild rpmbuild)
    if(_cxpkg_rpmbuild)
        list(APPEND CPACK_GENERATOR "RPM")
    endif()
    unset(_cxpkg_rpmbuild CACHE)
    set(CPACK_PACKAGE_FILE_NAME
        "cxlxviewer_linux_${_cxpkg_processor}_${PROJECT_VERSION}")
endif()
unset(_cxpkg_processor)

set(CPACK_PACKAGE_NAME "cxlxviewer")
set(CPACK_PACKAGE_VENDOR "hors")
set(CPACK_PACKAGE_VERSION "${PROJECT_VERSION}")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY
    "CXLXViewer - LX (Linear Executable) viewer: console, terminal and native GUI")
set(CPACK_PACKAGE_HOMEPAGE_URL "https://github.com/horsicq")
set(CPACK_PACKAGE_CONTACT "hors <horsicq@gmail.com>")
set(CPACK_PACKAGE_INSTALL_DIRECTORY "CXLXViewer")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE")
set(CPACK_RESOURCE_FILE_README "${CMAKE_CURRENT_SOURCE_DIR}/README.md")
if(MSVC)
    # Keep MSVC executables intact; a host GNU strip may rewrite PE headers.
    set(CPACK_STRIP_FILES OFF)
else()
    set(CPACK_STRIP_FILES ON)
endif()
set(CPACK_DEBIAN_PACKAGE_SECTION "devel")
set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
set(CPACK_DEBIAN_FILE_NAME DEB-DEFAULT)
set(CPACK_RPM_PACKAGE_LICENSE "MIT")
set(CPACK_RPM_PACKAGE_GROUP "Development/Tools")
set(CPACK_RPM_FILE_NAME RPM-DEFAULT)
set(CPACK_SOURCE_GENERATOR "TGZ")
set(CPACK_SOURCE_IGNORE_FILES "/build/;/\\.git/;/release/;__pycache__")
include(CPack)
