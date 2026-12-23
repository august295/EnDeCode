set(ProjectName "endecode")
if(BUILD_SHARED_LIBS)
    CreateTarget(${ProjectName} "Dll" "core")
    target_compile_definitions(${ProjectName} PRIVATE -DENDECODE_EXPORT)
else()
    CreateTarget(${ProjectName} "Lib" "core")
    target_compile_definitions(${ProjectName} PUBLIC -DENDECODE_STATIC)
endif()

target_link_libraries(${ProjectName} vcpkg-export::gmp)

# 供构建树/FetchContent 消费方使用的头文件目录
target_include_directories(${ProjectName} PUBLIC
    $<BUILD_INTERFACE:${ROOT_DIR}/include>
)

# 统一消费方目标名
add_library(endecode::endecode ALIAS ${ProjectName})

if(CMAKE_HOST_SYSTEM_NAME MATCHES "Windows")
    add_custom_command(TARGET ${ProjectName} POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "${GMP_ROOT}/bin/gmp-10.dll"
        "$<TARGET_FILE_DIR:${ProjectName}>"
        COMMENT "Copying gmp to output directory"
    )
elseif(CMAKE_HOST_SYSTEM_NAME MATCHES "Linux")
endif()
