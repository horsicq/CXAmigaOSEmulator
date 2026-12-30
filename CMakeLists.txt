cmake_minimum_required(VERSION 3.21)
project(CXAmigaOSEmulator VERSION 0.1.0 LANGUAGES C)

include(CTest)
set(_cx_frontend_dir "${CMAKE_CURRENT_SOURCE_DIR}/dep/xxemul")
if(NOT EXISTS "${_cx_frontend_dir}/cmake/NativeFrontend.cmake")
    set(_cx_frontend_dir "${CMAKE_CURRENT_SOURCE_DIR}/../_mylibs/xxemul")
endif()
set(CX_EMULATOR_DIR "${_cx_frontend_dir}" CACHE PATH "Directory containing the shared CXEmulator front end")
unset(_cx_frontend_dir)
include("${CX_EMULATOR_DIR}/cmake/NativeFrontend.cmake")
cx_native_frontends(CXAmigaOSEmulator amigaos amigaos m68k)

if(BUILD_TESTING)
    find_package(Python3 QUIET COMPONENTS Interpreter)
    if(Python3_Interpreter_FOUND)
        add_test(NAME CXAmigaOSEmulator.HunkBoundaries
            COMMAND "${Python3_EXECUTABLE}" "${CMAKE_CURRENT_SOURCE_DIR}/tests/hunk_boundaries.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.ExecMemory
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/exec_memory.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.ExecIO
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/exec_io.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.ExecTasks
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/exec_tasks.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.DosFiles
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/dos_files.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.DosPrograms
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/dos_programs.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.DosCLI
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/dos_cli.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
        add_test(NAME CXAmigaOSEmulator.Libraries
            COMMAND "${Python3_EXECUTABLE}" -B "${CMAKE_CURRENT_SOURCE_DIR}/tests/libraries.py"
                    "$<TARGET_FILE:CXAmigaOSEmulator>")
    endif()
endif()
