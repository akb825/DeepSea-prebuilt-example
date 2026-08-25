find_package(DeepSea COMPONENTS ApplicationSDLMain RenderBootstrap VectorDraw REQUIRED)
find_package(DeepSea COMPONENTS EasyProfiler QUIET)

set(shaderConfigs)
set(srgbShaderConfigs)
set(source TestVectorDraw.c
	TextureIcon.msl
	VectorElementFill.msl VectorElementLine.msl VectorElementImage.msl VectorElementTextColor.msl
		 VectorElementTextGradient.msl
	VectorElementFillSRGB.msl VectorElementLineSRGB.msl VectorElementTextColorSRGB.msl
		VectorElementTextGradientSRGB.msl)
if (TARGET DeepSea::RenderOpenGL)
	list(APPEND shaderConfigs glsl-1.1 glsl-1.5 glsl-4.0 glsl-es-1.0 glsl-es-3.0 glsl-es-3.2)
	list(APPEND srgbShaderConfigs glsl-1.5 glsl-4.0 glsl-es-3.0 glsl-es-3.2)
endif()
if (TARGET DeepSea::RenderVulkan)
	list(APPEND shaderConfigs spirv-1.0)
	list(APPEND srgbShaderConfigs spirv-1.0)
endif()
if (TARGET DeepSea::RenderMetal)
	if (IOS)
		list(APPEND shaderConfigs metal-ios-1.1)
		list(APPEND srgbShaderConfigs metal-ios-1.1)
	else()
		list(APPEND shaderConfigs metal-macos-1.1)
		list(APPEND srgbShaderConfigs metal-macos-1.1)
	endif()
endif()

add_test_executable(TestVectorDrawApp ${source})

target_link_libraries(TestVectorDrawApp
	PRIVATE DeepSea::RenderBootstrap DeepSea::ApplicationSDL DeepSea::VectorDraw)
ds_link_main_lib(TestVectorDrawApp DeepSea::ApplicationSDLMain)

ds_config_binary_dir(shaderDir shaders)
set(resourceDir ${CMAKE_CURRENT_BINARY_DIR}/resources)
set(imageDir ${CMAKE_CURRENT_BINARY_DIR}/images)
add_custom_target(TestVectorDrawApp_prepare
	COMMAND ${CMAKE_COMMAND} -E make_directory ${shaderDir}
	COMMAND ${CMAKE_COMMAND} -E make_directory ${resourceDir}
	COMMAND ${CMAKE_COMMAND} -E make_directory ${imageDir})

# Shaders
# Strip symbols and optimize to verify that this works with non-trivial shaders.
set(shaderOptions OUTPUT_DIR ${shaderDir} INCLUDE ${DEEPSEA_INCLUDE_DIR})
ds_compile_shaders(shaders FILE ${CMAKE_CURRENT_SOURCE_DIR}/VectorElementFill.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementLine.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementImage.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementTextColor.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementTextGradient.msl
	${CMAKE_CURRENT_SOURCE_DIR}/TextureIcon.msl
	OUTPUT TestVectorDraw.mslb
	CONFIG ${shaderConfigs} ${shaderOptions})
ds_compile_shaders(shaders FILE ${CMAKE_CURRENT_SOURCE_DIR}/VectorElementFillSRGB.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementLineSRGB.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementImage.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementTextColorSRGB.msl
	${CMAKE_CURRENT_SOURCE_DIR}/VectorElementTextGradientSRGB.msl
	${CMAKE_CURRENT_SOURCE_DIR}/TextureIcon.msl
	OUTPUT TestVectorDrawSRGB.mslb
	CONFIG ${srgbShaderConfigs} ${shaderOptions})
ds_compile_shaders_target(TestVectorDrawApp_shaders shaders
	DEPENDS TestVectorDrawApp_prepare)

# Shared resources
ds_create_vector_resources(resources FILE ${CMAKE_CURRENT_SOURCE_DIR}/resources.json
	OUTPUT ${resourceDir}/resources.dsvr)
ds_create_vector_resources_target(TestVectorDrawApp_resources resources
	DEPENDS TestVectorDrawApp_prepare)

# SVGs
file(GLOB svgFiles SVGs/*.svg)
foreach (svg ${svgFiles})
	get_filename_component(svgName ${svg} NAME_WE)
	ds_convert_svg(svgs FILE ${svg} OUTPUT ${imageDir}/${svgName}.dsvi)
endforeach()
ds_convert_svg_target(TestVectorDrawApp_svgs svgs
	DEPENDS TestVectorDrawApp_prepare)

ds_build_assets_dir(assetsDir TestVectorDrawApp)
set(assetsDir ${assetsDir}/TestVectorDraw-assets)
add_custom_target(TestVectorDrawApp_assets
	DEPENDS TestVectorDrawApp_shaders TestVectorDrawApp_resources
		TestVectorDrawApp_svgs
	COMMAND ${CMAKE_COMMAND} -E remove_directory ${assetsDir}
	COMMAND ${CMAKE_COMMAND} -E make_directory ${assetsDir}
	COMMAND ${CMAKE_COMMAND} -E copy_directory ${shaderDir} ${assetsDir}
	COMMAND ${CMAKE_COMMAND} -E copy_directory ${resourceDir} ${assetsDir}
	COMMAND ${CMAKE_COMMAND} -E copy_directory ${imageDir} ${assetsDir}
	COMMENT "Copying assets for TestVectorDrawApp")
add_dependencies(TestVectorDrawApp TestVectorDrawApp_assets)
